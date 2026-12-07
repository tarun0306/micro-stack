# Micro Stack

An e-commerce backend built as Go microservices. Account, product and order services talk over **gRPC**, and a **GraphQL gateway** gives a React storefront one API with **JWT** sign-in and role-based access.

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244c5a) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?logo=graphql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Architecture

```mermaid
flowchart LR
    UI["React storefront<br/>(Vite + TypeScript, Nginx)"] -->|GraphQL + JWT| GW["GraphQL gateway<br/>(gqlgen)"]
    GW -->|gRPC| A[Account service]
    GW -->|gRPC| P[Product service]
    GW -->|gRPC| O[Order service]
    O -->|gRPC| A
    O -->|gRPC| P
    A --> ADB[(account DB)]
    P --> PDB[(product DB)]
    O --> ODB[(order DB)]
```

| Service | Responsibility |
|---|---|
| `graphql` | Public GraphQL API (gqlgen). Issues and verifies HS256 JWTs, enforces `CUSTOMER` / `OPERATOR` roles, paginates queries. |
| `account` | Account sign-up and login with bcrypt-hashed passwords. Bootstraps an operator account. |
| `product` | Product catalogue with ranked PostgreSQL full-text search (`tsvector`, `websearch_to_tsquery`, `ts_rank`). |
| `order` | Places orders, pricing them by calling the account and product services over gRPC. |
| `frontend` | React + Vite storefront served by Nginx. |

Each service owns its own PostgreSQL database, and every contract is defined in Protocol Buffers (`*/**.proto`).

## Run locally

Requires Docker with Compose.

```bash
docker compose up --build
```

- Storefront: http://localhost:5173
- GraphQL API: http://localhost:8080

Defaults for local development (`JWT_SECRET`, `BOOTSTRAP_OPERATOR_NAME`, `BOOTSTRAP_OPERATOR_PASSWORD`) are set in `docker-compose.yaml`. Override them with environment variables for anything beyond local use.

## GraphQL API

```graphql
mutation { login(credentials: { name: "operator", password: "..." }) { token } }

query { products(query: "wireless", pagination: { skip: 0, take: 10 }) { id name price } }

mutation {
  createOrder(order: { accountId: "...", products: [{ id: "...", quantity: 2 }] }) {
    id totalPrice
  }
}
```

The full schema is in [`graphql/schema.graphql`](graphql/schema.graphql).

## CI/CD and deployment

- **GitHub Actions** ([`.github/workflows/docker-image.yml`](.github/workflows/docker-image.yml)) builds all five images in a matrix on every push to `main` and publishes them to **GitHub Container Registry**, tagged `latest` and with the commit SHA.
- **Production** uses [`docker-compose.prod.yaml`](docker-compose.prod.yaml) to run the published images against **Amazon RDS for PostgreSQL** over TLS (`sslmode=verify-full`). See [`.env.rds.example`](.env.rds.example) for the variables.

```bash
docker compose -f docker-compose.yaml -f docker-compose.prod.yaml up -d
```

## Tech stack

Go · gRPC · Protocol Buffers · GraphQL (gqlgen) · JWT · PostgreSQL · React · TypeScript · Vite · Nginx · Docker Compose · GitHub Actions · GHCR · Amazon RDS
