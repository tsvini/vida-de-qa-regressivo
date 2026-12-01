# Vida de QA · Regressivo do FlowDesk

Projeto do **módulo 4 do curso Vida de QA**: o regressivo de verdade do FlowDesk, com **Cypress + Cucumber** (cenários em Gherkin, em português).

## Como rodar

Precisa do **Node 22 ou mais novo**.

```bash
npm install
npx cypress open            # abre o Cypress com a tela dele
npm test                    # roda tudo no terminal
npm run test:smoke          # só os cenários @smoke
npm run test:regressivo     # só os cenários @regressivo
```

Os testes rodam contra o FlowDesk publicado: `https://tsvini.github.io/flowdesk/`

## Ligando um bug antigo de volta

O teste só vale se ele pegar o bug. Pra provar, o FlowDesk consegue trazer bugs antigos de volta:

```bash
npx cypress run --expose regressao=duplicado   # BUG-04: chamado em dobro com rede lenta
npx cypress run --expose regressao=rascunho    # BUG-07: rascunho aparece pra outra conta
npx cypress run --expose regressao=periodo     # Desafio 1: "últimos 7 dias" sem os de hoje
npx cypress run --expose regressao=layout      # botão "Novo chamado" some no celular
```

Com o bug ligado, o teste dele tem que ficar vermelho. Sem o bug, verde.

## Valendo a missão no FlowDesk

Cada prática do módulo tem uma missão. Rode o comando da aula, copie a saída do terminal (pode ser inteira) e cole na página **Regressivo** do FlowDesk:
https://tsvini.github.io/flowdesk/regressivo.html

O FlowDesk confere o spec e, na prova com o bug, se ele falhou pelo motivo certo.

## Ganchos do FlowDesk pra teste

| Na URL | O que faz |
|---|---|
| `?save=m4` | monta o estado do módulo 4 (Sprint 18) e entra com a conta de teste |
| `?regressao=duplicado,rascunho` | traz bugs antigos de volta nessa aba (vazio desliga) |
| `?api=rede` | o novo chamado vai pela rede em `servidor/chamados`, e quem responde é o teste (`cy.intercept`) |
| `?lento=1` | a busca demora um pouco mais, e cada vez um tanto diferente, como a rede de um CI |

## Episódios e gabaritos

Cada episódio tem uma branch com o código pronto do fim dele. Travou? Compara com o gabarito.

| Episódio | Branch | O que entra |
|---|---|---|
| EP22 · Estrutura que aguenta 200 testes | `ep22-gabarito` | steps por área, massa em fixtures, o primeiro fluxo crítico |
| EP23 · Clique duplo com rede lenta | `ep23-gabarito` | `cy.intercept` com atraso e contagem de pedidos |
| EP24 · Dois usuários, um navegador | `ep24-gabarito` | o vazamento do rascunho com duas contas |
| EP25 · O dono do relógio | `ep25-gabarito` | `cy.clock` e `cy.tick`: borda dos 7 dias e meia-noite |
| EP26 · Três telas, um cenário | `ep26-gabarito` | Esquema do Cenário com desktop, tablet e celular |
| EP27 · O teste que mente | `ep27-gabarito` | o teste instável do Rafael, consertado |
| EP28 · O teste passou. E agora? | `ep28-gabarito` | a revisão do PR do Rafael |
| EP31 · O primeiro pipeline | `ep31-gabarito` | `regressivo.yml` roda a cada pedido de revisão (`pull_request`) |
| EP32 · Nem tudo roda a cada pedido | `ep32-gabarito` | `smoke.yml` no pedido de revisão e o regressivo completo de madrugada (`cron`) |
| EP33 · Quando fica vermelho, o que o time vê | `ep33-gabarito` | artefato só quando falha: relatório, prints e vídeo |
| EP34 · Na minha máquina funciona | `ep34-gabarito` | fuso de Brasília no pipeline (`TZ`) e o teste do painel |
| EP36 · O vermelho da noite tem dono | `ep36-gabarito` | o pipeline abre (ou comenta) um card quando falha |
| EP39 · A primeira conversa com o servidor | `ep39-gabarito` | `cy.request`: a lista e o chamado 1, sem tela |
| EP40 · Criar um chamado sem clicar | `ep40-gabarito` | criar pelo servidor e buscar de volta |
| EP41 · Quando o servidor diz não | `ep41-gabarito` | chamado que não existe e chamado errado recusado |
| EP42 · Quem pode ver o quê | `ep42-gabarito` | o rascunho também é de quem escreveu no servidor (token) |
| EP43 · Testes de tela mais rápidos | `ep43-gabarito` | a massa entra pelo servidor e o teste só confere a tela |
| EP44 · O contrato | `ep44-gabarito` | todo chamado segue o contrato (fixture) |
| EP48 · O bug aparece num teste antes do conserto | `ep48-gabarito` | sessão: o token vale pelo menos 30 minutos |
| EP50 · O conserto chegou | `ep50-gabarito` | sessão: com "lembrar de mim", dura 30 dias |
| EP54 · O FlowDesk sem mouse | `ep54-gabarito` | o Tab segue a ordem do formulário |
| EP55 · O que o leitor de tela fala | `ep55-gabarito` | criar chamado pelo nome que o leitor de tela fala |
| EP56 · O robô da acessibilidade | `ep56-gabarito` | a tela inteira conferida de uma vez, sem problema grave |
| EP58 · A tela que funciona, mas demora | `ep58-gabarito` | com 2000 chamados, a lista abre em menos de 2 segundos |
| EP59 · Um limite de tempo pra cada tela | `ep59-gabarito` | orçamento de tempo por tela |
| EP63 · O teste que a IA escreveu | `ep63-gabarito` | o teste do chamado em dobro, revisado |

Os exercícios do EP27, do EP28 e do EP34 ficam em `exercicios/`, aqui na `main` (fora da pasta de testes, pra não rodarem sozinhos).

### Como pegar um arquivo do gabarito

É o mesmo caminho do EP22:

1. No rodapé do VS Code, clica no nome da branch (normalmente está `main`)
2. Digita o número da aula e escolhe a branch dela, por exemplo `ep36-gabarito`
3. Abre o arquivo que a aula mostra (o caminho aparece no vídeo, do lado da aba do editor) e compara com o seu. Se quiser, copia
4. Pra voltar pro seu trabalho, clica de novo no rodapé e escolhe `main`

Se a branch não aparecer na lista, o seu projeto foi clonado do seu fork, que só copia a `main`. Abre o repositório original no GitHub (`tsvini/vida-de-qa-regressivo`), troca a branch no botão do canto esquerdo e abre o arquivo por lá.

## O servidor do FlowDesk (módulo 6)

A pasta `servidor/` tem o servidor do FlowDesk que os testes de API usam. Não precisa instalar nada a mais.

```bash
npm run api                              # liga em http://localhost:3000/api/chamados
npm run api -- --regressao=cliente       # liga com um bug antigo
```

Bugs que dá pra ligar: `cliente`, `prioridade`, `cliente-fantasma`, `rascunho`, `nome-do-campo`, `lento`, `sessao` e `lembrar`. A lista com o que cada um faz está no começo de `servidor/index.js`.

Contas de teste: `voce@flowdesk.test` e `lucas@flowdesk.test`, as duas com a senha `teste123`.

Desafio 2 (FD-130): as fotos de um chamado ficam em `POST /api/chamados/:id/fotos`, com `{ "nome": "forno.jpg", "tipo": "image/jpeg", "tamanho": 2400000 }` (tamanho em bytes). `GET` na mesma rota lista as fotos.
