# Sales Tax Engine

![Go](https://img.shields.io/badge/Go-worker-00ADD8?logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Vue](https://img.shields.io/badge/Vue_3-admin_panel-4FC08D?logo=vuedotjs&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-15--3.5-4169E1?logo=postgresql&logoColor=white)

Calculates sales tax for deliveries in New York State from their coordinates. Built by a team of four for the BetterMe task at the INT20H hackathon.

In New York State the tax depends on where exactly the order is delivered: the state rate, the county rate and a surcharge in the Metropolitan Commuter Transportation District (MCTD) are added together. An order has only a latitude and a longitude, so the service finds the county by its real border and applies the right rates.

<p align="center">
  <img src="docs/images/orders.png" alt="Orders in the admin panel" width="820">
</p>

## Features

- **Real borders, not rectangles.** Official New York State shapefiles are loaded into PostGIS, and `ST_Contains` finds the county for each point with a spatial index.
- **CSV import.** Thousands of orders go to a Redis queue at once, so the API answers without waiting for the calculation.
- **Concurrent Go worker.** A pool of goroutines takes orders from the queue, and a separate goroutine writes the results in batches of up to 1,000. A local run in Docker processed 3,000 orders in 3.3 seconds, about 900 per second.
- **Transparent result.** Every order keeps its state, county and special rates, the total rate, the tax amount and the list of jurisdictions.
- **Safe repeats.** Results are saved with an upsert by order ID, so processing the same order again does not create a duplicate.
- **Admin panel.** Sign-in with JWT, CSV import, manual orders, search, sorting and pagination.

## Architecture

```mermaid
flowchart LR
    A[Admin panel<br/>Vue 3] -->|REST, JWT| B[API<br/>FastAPI]
    B -->|orders_queue| Q[(Redis)]
    Q --> W[Tax worker<br/>Go, worker pool]
    W -->|find the county| P[(PostgreSQL<br/>PostGIS)]
    W -->|batches of 1,000| P
    B -->|orders list| P
```

The API only accepts orders and puts them in the queue. All geography and tax calculation lives in the Go worker, so it can be scaled separately: several workers can read the same queue.

### How an order is processed

1. The API gives the order an ID and puts it in `orders_queue`.
2. A goroutine takes it with a blocking `BLPOP`.
3. PostGIS returns the county that contains the point, together with its rates.
4. The worker adds the rates and calculates the tax and the total.
5. The writer collects results and saves them when it has 1,000 of them or once a second.

## Quick start

You need Docker with Compose.

```bash
git clone https://github.com/yanferens/wellnes_tax_engine.git
cd wellnes_tax_engine
cp .env.example .env
docker compose up -d --build
```

The first start takes a few minutes: the database imports the shapefiles and converts them to GPS coordinates.

| Service | Address |
|---|---|
| Admin panel | <http://localhost:9020> |
| API documentation | <http://localhost:8000/docs> |

The local database has a demo user: `admin@gmail.com` with the password `admin`.

To try the import, save this as `orders.csv` and upload it in the admin panel:

```csv
latitude,longitude,subtotal
40.712776,-74.005974,125.50
40.758896,-73.985130,89.99
42.652580,-73.756230,60.00
```

> On Windows, keep LF line endings in `init-db.sh`, otherwise the database container will not run it.

## Tax rates

Rates are stored in the `tax_rates` table. New York City, Albany and Westchester are added on the first start, and a new county is one more row.

## Project structure

```
tax_worker_go/         Go worker: queue, PostGIS queries, tax calculation, batch writes
api_gateway_python/    FastAPI: sign-in, orders, CSV import
wellness-admin/        Vue 3 admin panel
geo_data/              New York State shapefiles
init-db.sh             shapefile import, tax rates, demo user
```

## Team

| | Role |
|---|---|
| [Yan Ferens](https://github.com/yanferens) | Team lead, backend |
| [Anna Kondriuk](https://github.com/xxieuss) | Frontend |
| [Nikita Koba](https://github.com/daibog9) | Frontend and API |

## Roadmap

- [x] Tax by county with the MCTD surcharge
- [x] CSV import through a queue
- [ ] City rates: the borders of the cities are already in the database
- [ ] Rates for all 62 counties
- [ ] Load test with 100,000 orders
