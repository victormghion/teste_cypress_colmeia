# 🐝 Testes Automatizados - Colmeia (QA Challenge)

Bem-vindo ao repositório de testes E2E (End-to-End) desenvolvidos para a aplicação **Colmeia**. Este projeto foi construído utilizando **Cypress** com o objetivo de garantir a qualidade e o pleno funcionamento das principais jornadas do usuário, identificando anomalias e validando fluxos críticos do sistema.

## 🚀 Tecnologias Utilizadas

- **[Cypress](https://www.cypress.io/)**: Framework principal para criação e execução dos testes E2E.
- **JavaScript**: Linguagem base utilizada na estruturação dos cenários de teste.
- **Node.js**: Ambiente de execução.

## 📋 Cenários de Teste Implementados

A suíte de testes foi estruturada de forma modular para cobrir as seguintes funcionalidades:

1. **Autenticação e Login (`1_login.cy.js`)**
   - Validação de credenciais.
   - Tratamento do bug da modal inesperada de erro com dados válidos.
2. **Dashboard (`2_dashboard.cy.js`)**
   - Acesso seguro pós-login.
   - Validação de falhas de renderização (ex: Dropdown do menu "Candidato" inativo).
3. **Bancos de Dados - Fluxo Básico (`3_bancos_de_dados.cy.js`)**
   - Acesso correto à listagem de bancos de dados navegando pelo menu lateral de Campanhas.
4. **Colmeia Forms (`4_colmeia_forms.cy.js`)**
   - Validação de carregamento da página (Bug evidenciado: conteúdo vazio/em branco).
5. **Atualização de Banco (`5_botao_atualizar.cy.js`)**
   - Criação de novo banco de dados e validação do bug no botão *Refresh* (o item recém-criado não aparece após a atualização).
6. **Arquivamento de Banco (`6_botao_arquivar.cy.js`)**
   - Processo de arquivamento de itens e validação do bug onde o item não consta na lista de arquivados.
7. **Pesquisa e Exclusão (`7_botao_pesquisar.cy.js`)**
   - Validação da barra de busca por itens recém-criados e do fluxo de exclusão de registros.

## ⚙️ Como Executar o Projeto

Siga os passos abaixo para rodar os testes na sua máquina local:

### Pré-requisitos
Certifique-se de ter o [Node.js](https://nodejs.org/) instalado.

### Instalação
Clone o repositório e instale as dependências:
```bash
git clone https://github.com/victormghion/teste_cypress_colmeia.git
cd teste_cypress_colmeia
npm install
```

### Rodando os Testes
Para abrir a interface gráfica do Cypress e assistir aos testes sendo executados passo a passo (Modo visual):
```bash
npx cypress open
```

Para rodar todos os testes de uma vez em segundo plano pelo terminal (Modo Headless):
```bash
npx cypress run
```

## 🐛 Observações de QA
Durante a criação dos scripts de automação, foram programadas asserções específicas para documentar bugs reais da aplicação de forma automatizada. Os testes não apenas navegam pelo sistema, mas falham de propósito ou identificam a ausência de elementos quando a aplicação apresenta um comportamento não esperado (como o botão de arquivados que não atualiza a lista).

---
*Desenvolvido como parte de um desafio de Quality Assurance (QA)* 🚀
