# Plataforma BDR - SUSEP

**Plataforma web para validação, exploração e análise de arquivos JSON da Base de Dados de Reclamações (BDR), com referência às orientações da SUSEP.**

Projeto desenvolvido por **Tiago Silva** para reunir, em uma interface única, validações técnicas e regulatórias, investigação de inconsistências e análises gerenciais de reclamações.

> **Portfólio / demonstração:** este repositório apresenta uma ferramenta independente, não oficial da SUSEP. A utilização não substitui os sistemas de envio, os manuais vigentes nem a revisão regulatória por profissionais responsáveis.

## O que a plataforma faz ?

- **Importação de JSONs:** seleção de pasta, arquivos avulsos ou geração de amostras sintéticas para demonstração.
- **Central de Validação:** resumo de conformidade, análise por campo e regra, contadores de erros/alertas e detalhamento das inconsistências com rastreabilidade até o registro.
- **Catálogo de Regras:** diferencia regras oficiais de verificações complementares e permite controlar sua aplicação, sinalizando quando a validação regulatória estiver incompleta.
- **Consulta de Registros:** leitura tabular dos campos originais do JSON, com pesquisa, filtros, ordenação e exportação CSV.
- **Produtos SUSEP:** consulta e armazenamento local da lista de produtos, comparação dos números presentes nos JSONs e consolidação de produtos distintos e ocorrências.
- **Classificadores:** análise dos campos `segmento` e `problema`, com códigos, descrições oficiais disponíveis, frequências e associações.
- **Análises gerenciais:** qualidade de preenchimento, perfil das reclamações, prazos, status, reclamantes, distribuição postal aproximada por CEP e comparativos.
- **Continuidade bimestral:** acompanhamento das reclamações pendentes (status `4`) entre competências até a atualização para um status encerrado (`1`, `2` ou `3`).
- **Exportações:** relatórios e tabelas em CSV/JSON, conforme a funcionalidade, com proteção de identificadores pessoais por padrão.

## Como utilizar ?

1. Abra a versão publicada no navegador ou o arquivo `index.html` localmente.
2. Use **Gerar amostra** para conhecer a ferramenta sem utilizar dados reais.
3. Navegue por **Orientações BDR**, **Central de Validação**, **Registros** e **Análises Gerenciais**.
4. Para validar arquivos próprios, selecione uma pasta ou arquivos `.json`.
5. Consulte os erros e alertas, investigue os registros e exporte os resultados quando necessário.
6. Se desejar comparar produtos com a base pública, acione explicitamente a consulta de produtos SUSEP.

> Os arquivos de reclamações são processados localmente no navegador. A consulta de produtos oficiais e a abertura de links externos podem exigir conexão com a internet. Não publique JSONs reais, CPFs, CNPJs, protocolos ou dados corporativos no repositório.

## Regras e conceitos importantes

- **Competência:** formato `AAAABB`, em que `BB` é o bimestre (`01` a `06`).
- **Status:** `1` Procedente, `2` Improcedente, `3` Parcialmente procedente e `4` Pendente de decisão.
- **Fotografias bimestrais:** um protocolo pendente pode aparecer em competências sucessivas; recorrência entre bimestres não significa necessariamente duplicidade indevida.
- **Severidades:** erros bloqueantes do schema/regras oficiais são separados de alertas e observações complementares.
- **Dicionários:** códigos regulatórios devem ser apresentados com nomenclatura oficial quando disponível; descrições ausentes não devem ser inventadas.

## Arquitetura

| Camada | Tecnologia / abordagem |
|---|---|
| Interface | HTML5, CSS3 e JavaScript nativo |
| Processamento | Web Worker no navegador |
| Visualização | Componentes e gráficos sem bibliotecas externas |
| Persistência local | Armazenamento do navegador para preferências e cache de produtos, quando disponível |
| Entrada | Arquivos JSON selecionados pelo usuário |
| Saída | Tabelas, indicadores e exportações CSV/JSON |
| Publicação | Hospedagem estática, por exemplo Vercel |

O processamento de reclamações foi projetado para ocorrer **no dispositivo do usuário**, sem enviar os arquivos a um servidor. A consulta de produtos é uma ação separada, iniciada pelo usuário, e depende das condições de acesso à fonte oficial.

## Executar localmente

Este projeto não requer `npm install`, framework ou etapa de compilação.

Se o repositório contiver o arquivo completo como `index.html`, basta abri-lo no navegador. Alguns recursos de seleção de diretórios ou consulta externa podem variar conforme navegador, permissões e contexto de segurança.

## Publicar no Vercel

1. Mantenha o HTML principal como `index.html` na raiz do repositório.
2. No Vercel, selecione **Add New > Project** e importe este repositório do GitHub.
3. Use **Framework Preset: Other** e deixe o **Build Command** vazio.
4. Publique com **Deploy**. Atualizações enviadas à branch de produção poderão gerar novos deployments.

## Privacidade e segurança

- Identificadores pessoais são mascarados por padrão nas visualizações e exportações, conforme as opções da interface.
- O código de uma página estática publicada é acessível aos visitantes: **não inclua segredos, credenciais ou dados internos no HTML**.
- O uso público deve preferir **amostras sintéticas**, sem dados de clientes ou reclamações reais.
- O armazenamento local é específico do navegador e pode ser apagado pelo usuário.
- O projeto não constitui um canal oficial de transmissão à SUSEP.

## Referências oficiais

- [Manual de Orientação para Envio de Dados (PDF)](https://www.gov.br/susep/pt-br/servicos/mercado/enviar-dados/arquivos/manual_orientacao_envio_dados_Mar2026.pdf/@@display-file/file)
- [Página de Manuais de Orientação](https://www.gov.br/susep/pt-br/servicos/mercado/enviar-dados/manual-de-orientacao)
- [Roteiro de Envio dos Arquivos de Dados de Reclamação - BDR](https://www.gov.br/susep/pt-br/servicos/mercado/enviar-dados/roteiro-de-envio-dos-arquivos-de-dados-de-reclamacao-de-ouvidorias)
- [Consulta Pública de Produtos SUSEP](https://www2.susep.gov.br/safe/menumercado/REP2/Produto.aspx/Consultar)
- [Sistema de Envio de Arquivos SUSEP](https://www2.susep.gov.br/safe/menumercado/recarq/LogOn/LogOn)

## Versão e evolução

**Última versão informada:** `v1.23.0` (Plataforma BDR - SUSEP). O histórico detalhado de alterações e o Prompt Mestre são mantidos na própria aplicação. Para publicações de portfólio, recomenda-se preservar as versões operacionais anteriores e manter `index.html` como cópia da versão aprovada para demonstração.

## Limitações

- O resultado depende da qualidade dos arquivos importados e da disponibilidade/atualidade das fontes oficiais.
- Algumas verificações são **analíticas e complementares**, não necessariamente exigências bloqueantes da SUSEP.
- A distribuição geográfica por prefixo de CEP é aproximada e não comprova UF ou município.
- A aplicação não substitui homologação, validação normativa independente nem o envio oficial.

## Autoria

**Tiago Silva**  
Lead Chapter Processos & Automação


## Aviso

Este repositório é uma **demonstração profissional**. Não representa um produto oficial da organização, não concede acesso a ambientes corporativos e não deve conter informações confidenciais. Marcas e nomes de terceiros, quando mencionados, pertencem a seus respectivos titulares.
