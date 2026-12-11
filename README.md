# Fatec Taquaritinga — Redesign (protótipo)

Protótipo de redesign do site da Fatec Taquaritinga, seguindo o Manual de Identidade Visual do Centro Paula Souza (jan/2026). Tudo em um único arquivo: `index.html`.

## O que tem

- **Home:** banner, acesso rápido, notícias, cursos, vestibular, institucional, editais e agenda.
- **Área do Aluno:** painel com disciplinas em curso, progresso no curso, pendências e alertas de frequência.
- **Notas:** notas e faltas por semestre, com gráfico de médias.
- **Declaração de matrícula:** documento A4 gerado na hora, com código de autenticidade, impressão/PDF e compartilhamento.
- **Acessibilidade:** aumentar/diminuir fonte, alto contraste, link "pular para o conteúdo" e navegação por teclado.
- **Ícones:** favicon e ícones para tela inicial (Android e iPhone), embutidos no arquivo.

## Como usar

Abra o `index.html` no navegador. Não precisa de build nem de servidor.

Para adicionar à tela inicial do celular, o arquivo precisa estar publicado em HTTPS (ex.: Netlify Drop). Depois, no Chrome do Android: menu **⋮** → **Adicionar à tela inicial**.

## Observações

- Os dados do aluno, notas e notícias são de demonstração e ficam no próprio `index.html`.
- O QR code da declaração é ilustrativo e não pode ser lido.
- Repositório privado: contém nome, foto e CPF reais.
