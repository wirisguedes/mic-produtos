# produtos

Projeto Spring Boot para gestão de produtos, com persistência em PostgreSQL e API REST.

## Tecnologias
- Java 21
- Spring Boot 3.4.4
- Spring Data JPA
- Spring Web
- Lombok
- PostgreSQL
- Docker Compose (serviço externo)

## Estrutura
- `src/main/java`: código-fonte principal
- `src/test/java`: testes automatizados
- `src/main/resources`: configurações (ex: application.properties)

## Comunicação

### API REST
O serviço expõe endpoints REST para cadastro, consulta e inativação de produtos.
- **Cadastro:** Criação de produtos via POST.
- **Consulta:** Busca de produtos por código via GET.
- **Inativação:** Inativa um produto (soft delete) via atualização do campo `ativo`.

#### Exemplo de entidade Produto
```java
@Entity
@Table(name = "produtos")
public class Produto {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long codigo;
    private String nome;
    private BigDecimal valorUnitario;
    private boolean ativo;
    // ...
}
```

#### Exemplo de uso do service

> **Nota:** O exemplo a seguir é apenas ilustrativo e não deve ser copiado diretamente para arquivos de código-fonte. Utilize-o apenas como referência para implementação dentro de métodos válidos em classes Java.

```java
Produto novo = new Produto();
novo.setNome("Produto Exemplo");
novo.setValorUnitario(BigDecimal.valueOf(10.0));
service.salvar(novo);
```

## Requisitos
- Java 21+
- Maven
- Docker e Docker Compose (para PostgreSQL)

## Como executar
1. **Suba o PostgreSQL:**
   - `docker-compose -f ../database/docker-compose.yml up -d`
2. **Compile e rode o projeto:**
   ```sh
   mvn clean install
   mvn spring-boot:run
   ```

## Testes
Execute:
```sh
mvn test
```

## Observações
- O campo `ativo` é utilizado para soft delete.
- Dados sensíveis e arquivos temporários estão protegidos pelo `.gitignore`.
- Ajuste as configurações de banco conforme o ambiente.
