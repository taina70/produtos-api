# 📦 API Simples de Produtos (Spring Boot)

Uma API REST básica construída em **Java com Spring Boot** para demonstração de conceitos fundamentais como inversão de controle, injeção de dependências e manipulação de rotas HTTP. 

O projeto simula a persistência de dados utilizando estruturas de dados em memória e está configurado para permitir integrações fullstack (Cross-Origin Resource Sharing - CORS ativado).

---

## 🛠️ Tecnologias Utilizadas

* **Java 17** (LTS)
* **Spring Boot 3.3.x**
  * Spring Web (Mapeamento de rotas REST)
* **Project Lombok** (Redução de boilerplate/código repetitivo)
* **Maven Wrapper** (Gerenciamento de dependências automatizado)

---

## 🏗️ Arquitetura do Projeto

A organização de pastas segue o padrão de mercado do ecossistema Java, assemelhando-se ao padrão MVC:

```text
src/main/java/com/example/demo/
│
├── controller/
│   └── ProdutoController.java    # Gerencia as rotas e requisições HTTP (Views/Controllers)
│
├── model/
│   └── Produto.java              # Classe que define a estrutura de dados (Schema/Entity)
│
└── DemoApplication.java          # Ponto de entrada (Main) que inicializa o servidor Tomcat
```

---

## 🚀 Como Executar o Projeto

Você não precisa ter o Maven instalado globalmente na sua máquina. O projeto utiliza o utilitário **Maven Wrapper (`mvnw`)**.

Abra o terminal na pasta raiz do projeto e execute o comando correspondente ao seu sistema operacional:

### No Windows (PowerShell ou CMD):
```powershell
.\mvnw.cmd spring-boot:run
```

### No Linux ou macOS:
```bash
chmod +x mvnw  # Necessário apenas na primeira execução para dar permissão
./mvnw spring-boot:run
```

O servidor embutido **Tomcat** iniciará automaticamente na porta **`8080`**.

---

## 🛣️ Endpoints da API

A API está configurada com a rota base `/api/produtos` e responde com objetos no formato JSON.

### 1. Listar Todos os Produtos
* **URL:** `http://localhost:8080/api/produtos`
* **Método:** `GET`
* **Exemplo de Resposta (JSON - HTTP 200 OK):**
```json
[
  {
    "id": 1,
    "nome": "Mouse Gamer",
    "preco": 250.0,
    "estoque": 10
  },
  {
    "id": 2,
    "nome": "Teclado Mecânico",
    "preco": 450.0,
    "estoque": 5
  }
]
```

### 2. Cadastrar Novo Produto
* **URL:** `http://localhost:8080/api/produtos`
* **Método:** `POST`
* **Cabeçalho Requerido:** `Content-Type: application/json`
* **Corpo da Requisição (Payload):**
```json
{
  "id": 4,
  "nome": "Headset HyperX",
  "preco": 399.90,
  "estoque": 8
}
```
* **Exemplo de Resposta (JSON - HTTP 201 Created):**
```json
{
  "id": 4,
  "nome": "Headset HyperX",
  "preco": 399.90,
  "estoque": 8
}
```

---

## 🔌 Integração Fullstack

A API possui a anotação `@CrossOrigin(origins = "*")` configurada na camada de Controller. Isso permite que qualquer aplicação frontend rodando localmente (como um app **React** na porta `3000` ou `5173`) consuma os dados via `fetch` ou `axios` sem disparar erros de política de CORS.
