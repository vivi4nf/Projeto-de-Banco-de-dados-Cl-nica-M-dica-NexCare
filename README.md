O projeto está organizado em arquivos SQL independentes, seguindo boas práticas de modularização e facilitando a manutenção do código:

1_DDL_Criacao_Tabelas.sql
Contém toda a Lógica de Definição de Dados (DDL), incluindo criação das tabelas, chaves primárias (PK), estrangeiras (FK) e tipos de dados.

2_DML_Insercao_Dados.sql
Agrupa os comandos de Manipulação de Dados (INSERT INTO) para povoamento inicial das tabelas, com registros de exemplo coerentes com o modelo lógico.

3_DQL_Consultas.sql
Arquivo dedicado às consultas (SELECT), demonstrando operações de filtragem, ordenação e junções entre tabelas.

4_DML_Atualizacao.sql
Inclui comandos de UPDATE e DELETE, utilizados para exemplificar operações de alteração e exclusão de registros.

Instruções de Execução

1. Execute primeiro o arquivo 1_DDL_Criacao_Tabelas.sql para gerar a estrutura do banco.


2. Em seguida, execute 2_DML_Insercao_Dados.sql para inserir os dados iniciais.


3. Opcionalmente, utilize os arquivos 3_DQL_Consultas.sql e 4_DML_Atualizacao.sql para realizar consultas e manipulações adicionais.


4. Pode ser executado em ambientes como MySQL Workbench, e PostgreSQL.
