# Evasão Acadêmica nos Cursos de Tecnologia da Informação no Brasil: uma analise de dados estrutural a partir do censo da educação superior

Análise exploratória e estatística sobre os padrões estruturais de desvinculação acadêmica nos cursos superiores de Computação e Tecnologias da Informação e Comunicação (TIC) no Brasil, desenvolvida como Trabalho de Conclusão de Curso (TCC) em Sistemas de Informação no **UNIBAVE**.

## Objetivo e Problema de Pesquisa

Apesar da forte demanda por profissionais de tecnologia no mercado brasileiro, os cursos superiores da área enfrentam elevados índices de saída antes da conclusão. Este projeto investiga **quais padrões estruturais estão associados à desvinculação acadêmica em TI no Brasil**, analisando a relação entre o volume de alunos e as dimensões da oferta: **modalidade de ensino**, **categoria administrativa** e **grau acadêmico**.

## Fonte dos Dados e Pipeline Metodológica

Os dados foram extraídos do Módulo Curso dos **Microdados do Censo da Educação Superior 2024 (INEP)**:

1. **Extração e Recorte Oficial:** Partindo de **720.349 registros** e 223 colunas, aplicou-se o filtro da taxonomia oficial **CINE Brasil (Área 06 – TIC)** e a remoção de ofertas sem movimentação, consolidando **73.134 ofertas ativas**, **800.222 matrículas** e **302.613 desvinculações**.
2. **Higienização de Dados (*Data Cleansing*):** Padronização em duas camadas na coluna de nomes de cursos — normalização textual (`UPPERCASE`, `strip` e decomposição Unicode `NFKD` para remoção de acentos) seguida de mapeamento semântico para unificar variações cadastrais (ex.: *"Sistema"* e *"Sistemas de Informação"*).
3. **Métrica de Estudo:** Cálculo da **Taxa de Desvinculação Anual Ponderada (%)**, evitando distorções causadas por turmas residuais ou polos de pequeno porte.
4. **Análise Estatística:** Cruzamentos descritivos (gráficos de barras e *boxplots*) e teste não paramétrico de **Correlação de Spearman** ($r_s$) utilizando apenas variáveis exógenas de fluxo (ingressantes e concluintes) para evitar endogeneidade matemática.

## Principais Resultados

* **O porte do curso não explica o abandono:** A Correlação de Spearman apontou associação monotônica praticamente nula entre a taxa de desvinculação e o número de ingressantes ($r_s = -0{,}07$) ou concluintes ($r_s = 0{,}01$), indicando que o fenômeno responde à estrutura da oferta, e não ao tamanho das turmas.
* **Contraste entre Presencial e EAD:** Em **9 dos 10 maiores cursos de TI**, a desvinculação no EAD supera o presencial (como em *Análise e Desenvolvimento de Sistemas*, que passa de **21,94%** para **31,00%**, e *Gestão da TI*, que atinge **38,65%**). A única exceção foi o curso genérico de *Tecnologia da Informação*, estável em ambas as modalidades (**12,84%** presencial vs. **12,05%** EAD).
* **Setor Público vs. Privado:** A rede privada concentra **81,3%** das matrículas e registra taxa global de **29,73%** (chegando a **32,7%** no EAD), contra **15,40%** na rede pública. Destaca-se que o **EAD Público (19,7%)** retém mais estudantes do que o **Presencial Privado (21,4%)**.
* **Pico Crítico nos Tecnológicos EAD:** Ao cruzar grau acadêmico e modalidade, os cursos Tecnológicos apresentam maior desvinculação tanto no presencial (**22,4%** vs. **15,8%** nos Bacharelados) quanto no ambiente virtual (**33,3%** vs. **28,4%**), atingindo o maior índice agregado do estudo.

## Visualizações

| Correlação de Spearman | Comparativo nos Top 10 Cursos |
| :---: | :---: |
| ![Correlação de Spearman](img/correlacao_spearman.png) | ![Comparativo por Modalidade](img/comparativo_por_modalidade.png) |

| Desvinculação por Rede de Ensino | Bacharelado vs. Tecnológico |
| :---: | :---: |
| ![Desvinculação por Categoria](img/desvinculacao_por_categoria.png) | ![Grau Acadêmico](img/grau_academico.png) |

## Estrutura do Repositório

```text
├── notebooks/
│   └── extrair_dados_tcc.ipynb   # Pipeline completa em Python (ETL, estatística e gráficos)
├── img/                               # Visualizações exportadas para o artigo e documentação
├── .gitignore                         # Ignora bases CSV brutas e arquivos temporários
├── requirements.txt                   # Bibliotecas Python utilizadas
└── README.md                          # Documentação principal do projeto
```

## Como Executar Localmente

1. Clone este repositório e instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Baixe os microdados oficiais do **Censo da Educação Superior 2024** no portal de [Dados Abertos do INEP](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-da-educacao-superior).
3. Extraia o arquivo `MICRODADOS_CADASTRO_CURSOS_2024.CSV` na raiz do projeto (ou ajuste o caminho na célula de leitura) e execute o notebook em `notebooks/analise_evasao_ti_2024.ipynb`.

## Autor

**Yuri Raldi Gesser Bohora**  
Bacharel em Sistemas de Informação — UNIBAVE  
