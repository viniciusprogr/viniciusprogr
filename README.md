<p align="center">
  <a href="https://viniciussr-portfolio.vercel.app">
    <img src="assets/banner.svg" alt="Vinicius de Santana Rodrigues, desenvolvedor backend Java em São Paulo. Buscando estágio ou vaga júnior." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://viniciussr-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portf%C3%B3lio-F89820?style=for-the-badge&logo=vercel&logoColor=0C2B48" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/vinicius-de-santana-rodrigues-709570207/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:vnsrodrigues10@gmail.com"><img src="https://img.shields.io/badge/E--mail-0C2B48?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://viniciussr-portfolio.vercel.app/curriculo.html"><img src="https://img.shields.io/badge/Curr%C3%ADculo-123A5F?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Currículo"></a>
  <a href="https://wa.me/5511986566345"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
</p>

Construo APIs e microsserviços em **Java 21 com Spring Boot e Quarkus**, e conecto **IA generativa** às regras de negócio com LangChain4j. Sou pós-graduado em Arquitetura e Desenvolvimento Java pela FIAP, bacharel em Ciência da Computação e começo Engenharia de Software na FIAP em fevereiro de 2027.

Estou buscando **estágio ou vaga júnior em backend Java**, em São Paulo ou remoto.

```java
public record Vinicius(String foco, List<String> stack, List<String> ia) {
    static Vinicius hoje() {
        return new Vinicius(
            "APIs, microsserviços e IA aplicada ao negócio",
            List.of("Java 21", "Spring Boot", "Quarkus", "Kafka", "PostgreSQL"),
            List.of("LangChain4j", "Gemini", "Claude", "Cursor")
        );
    }
}
```

## Projetos em destaque

| | Projeto | O que é |
|:-:|:--|:--|
| 🩺 | **[DocMatch](https://github.com/viniciusprogr/DocMatch/tree/develop)** | Recomenda hospitais e médicos a partir de um pedido em linguagem natural. 5 microsserviços com IA. |
| 🛒 | **[ecommerce-microservices-java](https://github.com/viniciusprogr/ecommerce-microservices-java)** | Pedidos de e-commerce com clientes, catálogo, estoque com reservas e API Gateway com JWT. |
| 🍔 | **[FoodAI](https://github.com/viniciusprogr/RecommendedFood)** | Assistente de restaurante com Gemini que chama métodos Java via Function Calling para calcular pedidos e validar entregas. |
| 🏦 | **[banking-service](https://github.com/viniciusprogr/banking-service)** | API Quarkus de agências bancárias que valida o CNPJ num serviço externo via REST Client. |
| 🧱 | **[CleanArquitetureCrudUsuario](https://github.com/viniciusprogr/CleanArquitetureCrudUsuario)** | API REST de usuários com Clean Architecture: casos de uso independentes do Spring e do banco. |

<details>
<summary><b>DocMatch: como funciona</b> (clique para abrir)</summary>
<br>

O usuário escreve *"quero um cardiologista perto de mim"*. A IA só entende o pedido; quem decide é o backend.

```mermaid
graph LR
    U[Usuário] -->|texto| G[API Gateway<br/>JWT e rate limit]
    G --> AI[AI Service<br/>LangChain4j]
    AI -->|intenção| R[Recommendation<br/>score]
    R --> M[Maps Service<br/>cache e circuit breaker]
    M --> GP[(Google Places)]
```

- **Ranking determinístico:** distância 40%, avaliação 30%, relevância 20% e especialidade 10%, com distância por Haversine.
- **Governança clínica:** sinais de emergência param o fluxo antes do LLM e orientam a ligar para o SAMU (192). O sistema não sugere especialidade a partir de sintomas.
- **Resiliência:** circuit breaker, retry e cache em Redis. Se o LLM cair, um extrator por regras assume.
- **Qualidade:** 38 classes de teste (incluindo Testcontainers) e CI no GitHub Actions com build das imagens Docker.

`Java 21` `Spring Boot 3.5` `Spring Cloud Gateway` `LangChain4j` `PostgreSQL` `Flyway` `Redis` `Resilience4j` `Docker`

</details>

<details>
<summary><b>ecommerce-microservices-java: o que tem dentro</b></summary>
<br>

- Serviços de clientes, produtos, estoque (com reservas) e pedidos com ciclo de vida completo.
- API Gateway com Spring Cloud Gateway, Spring Security e JWT.
- PostgreSQL com Flyway; testes com JUnit 5, Mockito, MockMvc, WebTestClient e Testcontainers.
- Documentação que explica o porquê de cada decisão, e CI no GitHub Actions.

`Java 21` `Spring Boot 3.4` `Spring Cloud Gateway` `PostgreSQL` `Flyway` `Testcontainers` `Docker`

</details>

<details>
<summary><b>FoodAI: IA que chama o código em vez de inventar</b></summary>
<br>

O Google Gemini conversa com o cliente e, via **Function Calling**, chama métodos Java da aplicação para calcular o total do pedido e validar a entrega.

```
Usuário → Spring Boot → LangChain4j → Gemini → @Tool em Java
```

`Java` `Spring Boot` `LangChain4j` `Gemini API` `MySQL` `Docker`

</details>

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,maven,postgres,mysql,mongodb,redis,kafka,rabbitmq&perline=9" alt="Java, Spring, Maven, PostgreSQL, MySQL, MongoDB, Redis, Kafka, RabbitMQ"><br>
  <img src="https://skillicons.dev/icons?i=docker,githubactions,git,github,aws,azure,angular,ts,idea&perline=9" alt="Docker, GitHub Actions, Git, GitHub, AWS, Azure, Angular, TypeScript, IntelliJ">
</p>

**Também:** Quarkus, Spring Security com JWT, Spring Data JPA, Spring Cloud Gateway, Resilience4j, Flyway, JUnit 5, Mockito, Testcontainers, Micrometer, LangChain4j e Google Gemini API.

<details>
<summary><b>Como uso IA no dia a dia</b></summary>
<br>

| Ferramenta | Onde | Para quê |
|:--|:--|:--|
| **Claude** | no chat | discutir arquitetura, revisar código, escrever testes e documentação |
| **Cursor** | no editor | autocompletar, refatorar mantendo o padrão do projeto, entender código novo |
| **Antigravity** | com agentes | delegar tarefas maiores e revisar cada alteração antes de aceitar |

A IA sugere; quem revisa e decide sou eu.

</details>

<details>
<summary><b>Experiência e formação</b></summary>
<br>

**Desenvolvedor backend Java (freelancer)**, jan/2025 até hoje<br>
APIs REST em Java 17/21 com Spring Boot, requisitos levantados direto com os clientes, páginas em Angular integradas ao backend.

**Desenvolvedor backend Java**, ICTI Solucion, fev/2024 a dez/2024<br>
Endpoints REST com Spring Boot e Spring Data JPA, autenticação com Spring Security e JWT, modelagem e SQL em PostgreSQL.

**Formação**
- Engenharia de Software, FIAP (fev/2027 a dez/2030, previsão)
- Pós-graduação em Arquitetura e Desenvolvimento Java, FIAP (concluída em jun/2026)
- Ciência da Computação, Centro Universitário FAM (concluída em dez/2024)

</details>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/viniciusprogr/viniciusprogr/output/snake.svg" alt="Cobrinha comendo o gráfico de contribuições">
</p>
