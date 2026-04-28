# 🚀 ContaFlux API

API de controle financeiro desenvolvida com Python e FastAPI, permitindo o gerenciamento de receitas e despesas com cálculo automático de saldo.

---

## 🧠 Funcionalidades

- Cadastro de transações (receitas e despesas)
- Listagem de transações
- Cálculo automático de saldo
- Estrutura organizada seguindo boas práticas de backend

---

## ⚙️ Tecnologias utilizadas

- Python
- FastAPI
- SQLAlchemy
- SQLite
- Uvicorn

---

## 📡 Endpoints

### ➕ Criar transação
POST /transactions

### 📋 Listar transações
GET /transactions

### 💰 Obter saldo
GET /balance

---

## ▶️ Como executar o projeto

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
