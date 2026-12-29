# VARA Backend

The Java 25 / Spring Boot backend for VARA.

## Local development

```sh
docker compose up -d postgres
./mvnw spring-boot:run
./mvnw test
```

Copy `.env.example` to `.env` when environment-based secret configuration is needed. Do not commit credentials.
