# Foodigo

Full-stack restaurant menu and ordering app. It provides a customer ordering experience and an admin dashboard to manage the menu, categories, orders and customers.

## Run locally

1. Install [Node.js 20+](https://nodejs.org/) and start MongoDB locally (or set a MongoDB Atlas URL).
2. Copy `server/.env.example` to `server/.env` and set values.
3. Install and run:

```bash
npm install
npm run install:all
npm run seed
npm run dev
```

Open http://localhost:5173. The seed admin account is `admin@foodigo.test` / `Admin@123`.

## API

All API routes are under `/api`. Protected management endpoints require `Authorization: Bearer <token>` and admin role.

- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/categories`, `POST|PUT|DELETE /api/categories/:id`
- `GET /api/menu`, `POST|PUT|DELETE /api/menu/:id`
- `GET|POST /api/orders`, `PUT /api/orders/:id/status`
- `GET /api/customers`
