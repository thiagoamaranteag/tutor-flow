# tutor-flow

Um mentor de estudos que roda no [Claude Code](https://code.claude.com/docs). Ele ajuda em assuntos com muitos tópicos (certificações, concursos, linguagens, matemática), usando as 7 condições do fluxo, descritas por Owen Schaffer e apresentadas por [Seiiti Arata](https://youtu.be/iUHXDdlwaBQ).

## O que ele faz

- Faz um onboarding sobre objetivo, prazo, matérias, nível e tempo por sessão.
- Monta um plano de estudos em passos pequenos.
- Abre cada sessão com uma meta concreta e encerra com o próximo passo.
- Aplica quizzes e a técnica Feynman, com feedback imediato.
- Ajusta a dificuldade quando está fácil demais ou travando.
- Registra as sessões e mostra a evolução em gráficos no terminal.

## Requisitos

- Claude Code instalado e autenticado.
- Git.

## Como usar

```bash
git clone https://github.com/thiagoamaranteag/tutor-flow
cd tutor-flow
claude --agent tutor-flow
```

Na primeira conversa, diga o que quer estudar. Por exemplo:

> Quero me preparar para uma certificação AWS. Tenho 30 minutos por dia.

Para retomar, rode o mesmo comando na mesma pasta. O agente lê os arquivos salvos e continua de onde parou.

Outros pedidos úteis:

- "Me faz um quiz sobre o tópico de hoje."
- "Está muito difícil, travei."
- "Mostra minha evolução."
- "Quero adicionar uma matéria nova."
- "Vamos encerrar a sessão." (use para garantir o registro antes de sair)

## Onde ficam seus dados

```text
state/
  profile.json    objetivo e preferências
  plan.md         plano de estudos
  progress.json   histórico de sessões
  journal.md      observações do mentor
studies/
  <materia>/
    notes.md      anotações por matéria
```

Os arquivos são gravados localmente, mas o que o agente lê é enviado ao modelo como parte da conversa. Evite registrar senhas ou dados sensíveis.

`state/` e `studies/` estão no `.gitignore`, então não entram nos commits. Faça backup deles se quiser preservar seu histórico.

## Limitações

- O agente não acessa a internet. Confira editais, datas e versões de provas nas fontes oficiais.
- Ele não tem relógio: vai perguntar o horário e os minutos estudados.
- Ele pode errar. Valide o conteúdo importante na documentação oficial.

## Estrutura do repositório

```text
.claude/agents/tutor-flow.md   definição do agente
.gitignore
README.md
```
