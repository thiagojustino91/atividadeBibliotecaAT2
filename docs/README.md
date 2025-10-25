## API Reference

### Produtos

#### GET/produtos
- **Descrição**:"Obtém uma lista de Produto"
- **Response**:Array de Produtos

#### POST/produtos
- **Descrição**:"Criar um novo Produto"
- **Body**:
````
{
    "nomeProduto": "ProdutoExemplo"
    "precoProduto": 00,00
}
````

- **Response**
````
{
    "massege": "Produto cadastrado com sucesso!"
}
````
- **Error Response**:
````
{
  "erro": "Campos obrigatorio não preenchidos"!
}
````
---------------------------------------------------------------------------------------

### Livros

#### GET/Livros
- **Descrição**:"Obtém uma lista de Livros"
- **Response**:Array de Livros

#### MÉTODO /caminho/pathParameter
- **Descrição**: "Busca o livro por Titulo ou qualquer palavra do Titulo"
- **Parameters** " Fornece o livro pela Busca de Titulo executada"

#### POST/Livros
- **Descrição**:"Cadastrar um novo Livro"
- **Body**:
 **json**
````
{
            "titulo": "nome",
            "anoPublicacao": 0000,
            "qtdExemplares": 000,
            "idAutor": UUID
}
````

- **Response**
````
{
    "massege": "Livro cadastrado com sucesso!"
}
````
- **Error Response**:
````
{
  "erro": "Campos obrigatorio não preenchidos"!
}
````




