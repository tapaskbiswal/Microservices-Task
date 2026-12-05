# Microservices-Task â€“ Dockerized Node.js Microservices

Four Node.js (Express) microservices containerized with Docker and orchestrated with Docker Compose.

| Service | Port | Dockerfile |
|---|---|---|
| user-service | 3000 | `Microservices/user-service/Dockerfile` |
| product-service | 3001 | `Microservices/product-service/Dockerfile` |
| order-service | 3002 | `Microservices/order-service/Dockerfile` |
| gateway-service | 3003 | `Microservices/gateway-service/Dockerfile` |

All services join the bridge network `microservices-net`, so the gateway reaches the others by service name (e.g. `http://user-service:3000`).

## Project Structure
```
.
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ README.md
â”œâ”€â”€ Screenshot/
â””â”€â”€ Microservices/
    â”œâ”€â”€ user-service/       (app.js, package.json, Dockerfile)
    â”œâ”€â”€ product-service/
    â”œâ”€â”€ order-service/
    â””â”€â”€ gateway-service/
```

## Dockerfile (same pattern for every service)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE <port>
CMD ["node", "app.js"]
```

## Setup Instructions
Prerequisites: Docker Desktop (running) and Git.

```bash
git clone https://github.com/tapaskbiswal/Microservices-Task.git
cd Microservices-Task
docker-compose up --build
```
Add `-d` to run in the background. Stop and remove everything with `docker-compose down`.

## How to Test Each Service

| Service | Test |
|---|---|
| User | `curl.exe http://localhost:3000/users` |
| Product | `curl.exe http://localhost:3001/products` |
| Order | `curl.exe http://localhost:3002/orders` |
| Gateway â€“ users | `curl.exe http://localhost:3003/api/users` |
| Gateway â€“ products | `curl.exe http://localhost:3003/api/products` |
| Gateway â€“ orders | `curl.exe http://localhost:3003/api/orders` |
| Health (any service) | `curl.exe http://localhost:<port>/health` |

Create an order through the gateway (PowerShell):
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:3003/api/orders -ContentType "application/json" -Body '{"userId":1,"productId":2}'
```
`/orders` returns `[]` until an order is created. Orders are stored in memory and reset when the container restarts.

Gateway requests (port 3003) are forwarded to the internal services over the Docker network, so they return the same data as the direct service ports.

## Troubleshooting
- **Cannot connect to the Docker daemon** â€“ start Docker Desktop and wait until it is running.
- **Port already in use** â€“ stop the process using the port, or change the host port in `docker-compose.yml` (e.g. `"4000:3000"`).
- **Gateway returns "Error fetching ..."** â€“ the target service is down; check `docker ps` and `docker-compose logs <service>`.
- **Changes not applied** â€“ rebuild with `docker-compose up --build`.
- **Stale containers/networks** â€“ run `docker-compose down --remove-orphans`, then start again.
- **`docker-compose` not found** â€“ use `docker compose` (with a space).
- **JSON error with curl on PowerShell** â€“ use `Invoke-RestMethod` as shown above.

## Screenshots

### Dockerfile
![Dockerfile](Screenshot/Dockerfile.png)

### docker-compose.yml
![docker-compose.yml](Screenshot/docker-compose%20yml.png)

### docker-compose up --build
![compose up](Screenshot/docker-compose%20up%20--build.png)

### Running containers (docker ps)
![docker ps](Screenshot/docker%20ps.png)

### Docker Desktop
![docker desktop](Screenshot/dockerdesktop.png)

### User service – http://localhost:3000/users
![user](Screenshot/localhost3000users.png)

### Product service – http://localhost:3001/products
![product](Screenshot/localhost3001products.png)

### Order service – http://localhost:3002/orders
![order](Screenshot/httplocalhost3002orders.png)

### Gateway – http://localhost:3003/api/users
![gateway users](Screenshot/httplocalhost3003apiusers.png)

### Gateway – http://localhost:3003/api/products
![gateway products](Screenshot/httplocalhost3003apiproducts.png)

### Gateway – http://localhost:3003/api/orders
![gateway orders](Screenshot/httplocalhost3003apiorders.png)