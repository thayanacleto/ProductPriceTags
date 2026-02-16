# Descrição do Projeto 

![Java](https://img.shields.io/badge/Java-17-blue) 
![License](https://img.shields.io/badge/License-MIT-green)

Este projeto em Java tem como objetivo criar um programa que lê os dados de N produtos, fornecidos pelo usuário, e exibe a etiqueta de preço de cada produto na ordem em que foram digitados.

O programa diferencia os tipos de produtos:

Produto comum: possui apenas nome e preço.

Produto usado: possui nome, preço e data de fabricação. A data deve ser exibida na etiqueta de preço.

Produto importado: possui nome, preço e taxa de alfândega, que deve ser adicionada ao preço final do produto.

O usuário fornece todos os dados via teclado, e o programa exibe as informações completas de cada produto, incluindo os detalhes específicos conforme o tipo.

# Funcionalidades

Leitura de múltiplos produtos de tipos diferentes (comum, usado, importado).

Armazenamento dos produtos em uma lista.

Exibição das etiquetas de preço com todos os detalhes relevantes.

Tratamento de preços para produtos importados, somando a taxa de alfândega ao valor final.

# Estrutura do Projeto 

CONTROLE DE PRODUTOS/
│
│├─ application/
│   │   └─ Program.java
│   ├─ entities/
│   │   ├─ Product.java
│   │   ├─ UsedProduct.java
│   │   └─ ImportedProduct.java
│
└─ README.md 


# Exemplo de Uso 
Enter the number of products: 3
Product #1 data:
Common, used or imported(c/u/i)? c
Name: Notebook
Price: 3500.00

Product #2 data:
Common, used or imported(c/u/i)? u
Name: Chair
Price: 150.00
Manufacture date (DD/MM/YYYY): 15/03/2020

Product #3 data:
Common, used or imported(c/u/i)? i
Name: Phone
Price: 2000.00
Customs fee: 300.00

PRICE TAGS:
Notebook - $3500.00
Chair (used) - $150.00 (Manufacture date: 15/03/2020)
Phone - $2300.00 (Customs fee: $300.00)
 

# Licença

Este projeto está licenciado sob a MIT License.
