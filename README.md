# Disciplina OO2 - Exemplo App Completo

## Download do Projeto

1. Clone o projeto para a pasta **"eclipse-workspace"**:

```
git clone https://github.com/vcandrade/ExemploAppCompleto
```

- Alternativa: Faça download e descompacte o projeto na pasta **"eclipse-workspace"**.

## Configure a Base de Dados

1. Crie uma base de dados com o nome de **"utfprdb"** no MySQL.

2. Na raiz do projeto Java, há uma pasta com o nome de **"database"**, nela há um arquivo chamado **"utfprdb.sql"**. Este arquivo deve ser importado para a base de dados **"utfprdb"**, criada no passo 1.

**Obs.:** Esta base contém duas tabelas: **"curso"** e **"aluno"**, nelas há registros previamente cadastrados.

## Configure o Projeto no Eclipse IDE

1. Importe o projeto para o eclipse: *File* > *Import* > *General* > *Existing Projects into Workspace*.
2. Execute o arquivo **"BancoDadosTeste.java"** disponível na pasta **"src/test/java"**.
