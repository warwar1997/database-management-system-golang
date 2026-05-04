# Run Guide

This repository contains multiple independent Go projects. Run commands from each project directory.

## Prerequisites

- Go installed (1.22+ recommended)
- Optional: PostgreSQL for `go-postgres-api`

If `go` is not recognized in your terminal on Windows, reopen terminal after installation.

## 1) go-api

```powershell
cd "go-api"
go run main.go
```

Server starts on `http://localhost:10000`.

### Quick API checks

```powershell
curl http://localhost:10000/articles
curl http://localhost:10000/article/1
```

## 2) go-database (GokuDB)

```powershell
cd "go-database"
go run main.go
```

Starts an interactive CLI database menu.

## 3) go-postgres-api

Create `.env` from example:

```powershell
cd "go-postgres-api"
copy .env.example .env
```

Update `.env` with your real PostgreSQL credentials, then run:

```powershell
go run main.go
```

Server starts on `http://localhost:8080`.

## 4) go-channels

Simple example:

```powershell
cd "go-channels"
go run .\simple-example
```

Server-style channels example:

```powershell
go run .\server-example
```

## 5) grpc-server

Start gRPC server:

```powershell
cd "grpc-server"
go run .\server
```

In another terminal, run client:

```powershell
cd "grpc-server"
go run .\client
```

## 6) go-practice

```powershell
cd "go-practice"
go run main.go
```

## 7) simple-go-server

```powershell
cd "simple-go-server"
go run main.go
```

Server starts on `http://localhost:8080`.

## Module sanity check

For any project with `go.mod`:

```powershell
go test ./...
```
