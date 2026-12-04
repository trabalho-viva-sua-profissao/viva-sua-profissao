# Projeto Viva Sua Profissão

Template inicial da disciplina **Administração de Websites** (Curso Técnico em Desenvolvimento de Sistemas).

## Estrutura de Pastas

```text
├── index.html               # Página inicial do portal
├── css/
│   └── style.css            # Estilos globais e variáveis de cores
├── img/                     # Pasta para banner e imagens do grupo
└── pages/
    ├── habilidades.html     # Habilidades, formação e mercado
    ├── materiais.html       # Banner, proposta de e-book e esboço de landing page
    └── sobre.html           # Mapa do site e justificativa técnica
```

## Como publicar no GitHub Pages (Aula 2)

1. Crie um repositório público no GitHub (ex.: `viva-sua-profissao`).
2. Envie todos os arquivos mantendo exatamente esta estrutura de pastas.
3. No repositório, acesse **Settings > Pages**.
4. Em **Source**, selecione `Deploy from a branch`, escolha a branch `main` e a pasta `/ (root)` e clique em **Save**.
5. Aguarde cerca de 1 minuto e acesse o link gerado (`https://seu-usuario.github.io/viva-sua-profissao/`).

## Regras de Ouro para Não Quebrar o Site

- **Nunca** use barra `/` no início de links ou imagens (use `css/style.css` e não `/css/style.css`).
- Nomeie imagens e arquivos sempre em **letras minúsculas, sem espaços e sem acentos** (ex.: `banner-principal.png`).
  
AULA 30/11
Analise de Requisitos
- Persona:
- Estudantes do ensino médio 16/17 anos
- Duvida: Conhecer sobre essa area de desenvolvedor front end e saber onde pode trabalhar
- Onde achar: https://trabalho-viva-sua-profissao.github.io/viva-sua-profissao/template-viva-sua-profissao/index.html
- Iniciantes na área da tecnologia
- Duvida: Esta querendo escolher qual melhor área de TI, habilidades que precisa desenvolver e como funciona o mercado de trabalho do desenvolvedor front end.
- Onde achar: https://trabalho-viva-sua-profissao.github.io/viva-sua-profissao/template-viva-sua-profissao/pages/habilidades.html
 
- Especificação Técnica: RF, RNF e RN:
- RF02 - O usuário poder visualizar as imagens do site (elas precisam carregar e ter boa qualidade).
- RF03 - O usuario precisa conseguir preencher o formulário para receber o ebook grátis.
- RNF02 - Todas as imagens do site devem ter ALT(descrições alternativas) para pessoas com deficiência.
- RN01 - O site funciona exclusivamente como um guia para quem quer conhecer sobre a carreia de um desenvolvedor Front-End.
  
- Divisão de Funções:
- Laura Beatriz: Front-End e Back-End
- Ketlen Santiago: Experiencia (UX/UI) e conteúdo


- aula 04/12
- mapa do site
-                                        (0-inicio)
- (1-habilidades e mercado)            (2-materias e book)              (3-sobre o projeto)
- 0-(dia a dia,Atividade Principal,Ferramentas Utilizadas, Onde Pode Trabalhar)
- 1-(Habilidades, Formação & Mercado em Front-End / Habilidades Técnicas / Habilidades Comportamentais/ Trilha Recomendada de Primeiros Passos)
- 2-(Materiais de apoio para iniciantes / Guia Rápido: Primeiros Passos em Front-End / Receba o E-book Gratuitamente / Esboço de Landing Page)
- 3-(estrutura de Navegação Mapa do Site / Arquitetura do Site )



