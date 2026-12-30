# Plataforma Multi-Backend com Proxy Reverso Nginx

![CI](https://github.com/yagojardimm/react-express-flask-proxy/actions/workflows/ci.yml/badge.svg)

Plataforma fullstack containerizada com **Docker Compose** integrando dois backends independentes em linguagens distintas (**Node.js/Express** e **Python/Flask**), roteados por um **Proxy Reverso Nginx** em rede interna isolada com **autenticação JWT compartilhada** e revogação de sessão via blacklist no MongoDB.

---

## Arquitetura

```mermaid
flowchart LR
    Browser["Cliente / Browser (:8080)"] --> Nginx["Nginx Proxy Reverso\n(React SPA + Roteamento)"]
    Nginx -->|"/api/*"| NodeAPI["Backend Node.js (Express :3000)\nAuth JWT · RBAC · Usuários"]
    Nginx -->|"/api-flask/*"| FlaskAPI["Backend Python (Flask + Gunicorn :5000)\nCRUD de Itens · Validação JWT"]
    NodeAPI --> Mongo[("MongoDB\nUsuários + Blacklist JWT")]
    FlaskAPI -.->|"Validação de Blacklist"| Mongo
    FlaskAPI --> SQLite[("SQLite\nPersistência de Itens")]
```

---

## Serviços do Ecossistema
- **Frontend (React + Tailwind CSS v4):** empacotado com Vite e servido via **Nginx** na porta pública `8080`.
- **Backend Node.js (Express):** autenticação JWT, revogação via blacklist no MongoDB, RBAC (`admin`) e CRUD de usuários (porta interna `3000`).
- **Backend Python (Flask + Gunicorn):** validação do mesmo JWT compartilhado, rate limiting e CRUD de itens persistidos em SQLite via volume Docker (porta interna `5000`).
- **MongoDB:** isolado na rede interna Docker (`app-network`), sem exposição direta de porta para o host.

---

## Estrutura do Projeto

```text
react-express-flask-proxy/
├── frontend/                   # Aplicação React (Vite + Tailwind) e nginx.conf
├── backend/                    # API Node.js (Express + MongoDB + JWT)
│   └── FlaskCrud/              # API Python (Flask + SQLAlchemy + SQLite)
├── .github/workflows/ci.yml    # Pipeline de CI (Node, Flask e build React)
├── .env.example                # Variáveis de ambiente obrigatórias
└── docker-compose.yml          # Orquestração em rede Docker isolada
```

---

## Como Executar

### 1. Clonar o repositório
```bash
git clone https://github.com/yagojardimm/react-express-flask-proxy.git
cd react-express-flask-proxy
```

### 2. Configurar variáveis de ambiente
```bash
cp .env.example .env
```
Defina uma chave forte em `JWT_SECRET` e credenciais seguras para o MongoDB antes de iniciar os containers.

### 3. Subir todos os serviços
```bash
docker compose up --build
```

### 4. Acessar a aplicação
- **Aplicação Web + Proxy:** `http://localhost:8080`
- **Credenciais iniciais (seeding automático):** usuário `admin` / senha `admin`

---

## Endpoints via Proxy Reverso Nginx

### Autenticação e Usuários (`/api/*` -> Express)
| Método | Rota | Descrição | Acesso |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/login` | Autentica e retorna token JWT | Público |
| `POST` | `/api/logout` | Revoga o token JWT na blacklist do MongoDB | JWT |
| `GET / POST / PUT / DELETE` | `/api/user` | CRUD completo de usuários | Admin |

### Gerenciamento de Itens (`/api-flask/*` -> Flask)
| Método | Rota | Descrição | Acesso |
| :--- | :--- | :--- | :--- |
| `GET` | `/api-flask/api/itens` | Lista itens cadastrados | JWT |
| `GET` | `/api-flask/api/itens/<id>` | Detalhes de um item | JWT |
| `POST` | `/api-flask/api/itens` | Cria um novo item | JWT |
| `PUT` | `/api-flask/api/itens/<id>` | Atualiza um item | JWT |
| `DELETE` | `/api-flask/api/itens/<id>` | Remove um item | JWT |

---

## Testes Automatizados

### Backend Node.js
```bash
cd backend
npm ci
npm test
```

### Backend Python (Flask)
```bash
cd backend/FlaskCrud
pip install -r requirements.txt
JWT_SECRET=test_jwt_secret python -m unittest discover -s tests -v
```

---

## Suporte a HTTPS / TLS em Produção

O projeto já possui template pronto para HTTPS na porta `8443` (container não-root):
1. Adicione `certs/server.crt` e `certs/server.key` na raiz do projeto.
2. Descomente o bloco HTTPS em `frontend/nginx.conf`.
3. Descomente a porta `8443:8443` e o volume `./certs:/etc/nginx/certs:ro` em `docker-compose.yml`.
4. Reinicie com `docker compose up --build -d`.
