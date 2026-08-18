# ☀️ SunView

> **Acessibilidade que se adapta ao seu ambiente.**

O **SunView** é um projeto de acessibilidade web desenvolvido para pessoas que precisam utilizar dispositivos em situações que dificultam a visualização e a concentração, especialmente **sob luz solar intensa** e em **ambientes barulhentos**.

A proposta é demonstrar que acessibilidade não se limita a pessoas com deficiências permanentes. Ela também pode melhorar a experiência de quem está enfrentando uma **restrição temporária ou contextual**, como utilizar o celular na rua sob o sol forte ou tentar se concentrar durante uma viagem de ônibus.

---

## 🎯 Objetivo

O objetivo do SunView é adaptar a interface de acordo com o contexto em que o usuário está.

O projeto possui dois modos principais:

### ☀️ Modo Sol

Criado para pessoas que estão utilizando o celular ou computador **sob luz solar forte**.

Quando ativado, o site realiza mudanças visuais para facilitar a leitura:

* Aumenta o contraste da interface;
* Utiliza fundos mais claros;
* Destaca textos e informações importantes;
* Reduz elementos visuais desnecessários;
* Torna botões e componentes mais fáceis de identificar;
* Melhora a legibilidade em ambientes externos.

**Problema solucionado:**

> "Estou na rua e o sol está muito forte. Não consigo enxergar direito o conteúdo da tela."

---

### 🔊 Modo Barulho + Concentração

Criado para situações como:

* 🚌 Ônibus;
* 🚇 Metrô;
* 🚉 Estação;
* 🏙️ Rua movimentada;
* ☕ Cafeteria;
* 🏫 Ambiente escolar;
* 👥 Locais com muitas pessoas conversando.

O objetivo é **reduzir distrações e facilitar a concentração**, especialmente quando o usuário está sem fones de ouvido em um ambiente barulhento.

Ao ativar o modo, a interface:

* Reduz elementos visuais desnecessários;
* Simplifica a navegação;
* Destaca apenas as informações importantes;
* Aumenta a organização do conteúdo;
* Reduz animações e estímulos;
* Utiliza uma apresentação mais limpa;
* Cria uma experiência visual mais focada.

**Problema solucionado:**

> "Estou no ônibus, sem fone de ouvido, está muito barulho e estou tendo dificuldade para me concentrar no que estou lendo."

---

# ✨ Funcionalidades

## ☀️ Adaptação para luz solar

O usuário pode ativar o **Modo Sol** manualmente para adaptar a interface a ambientes externos com muita luminosidade.

## 🔊 Ambiente barulhento

O usuário pode ativar o **Modo Barulho + Concentração** para reduzir distrações visuais e facilitar a leitura em ambientes com muito ruído.

## 🎯 Modo concentração

A interface pode ser simplificada para manter o foco somente no conteúdo principal.

## ⌨️ Controle pelo teclado

As funções principais podem ser utilizadas sem depender exclusivamente do mouse.

O usuário pode navegar utilizando:

* `Tab`
* `Shift + Tab`
* `Enter`
* `Espaço`
* `Esc`

## 📱 Design responsivo

O SunView foi desenvolvido para funcionar em diferentes tamanhos de tela:

* Smartphones;
* Tablets;
* Notebooks;
* Desktops.

## ⚡ Alteração dinâmica

As mudanças de acessibilidade são realizadas dinamicamente com **JavaScript**, sem necessidade de recarregar a página.

---

# 🧠 Acessibilidade Situacional

O SunView utiliza o conceito de **acessibilidade situacional**.

Isso significa que uma pessoa não precisa possuir uma deficiência permanente para se beneficiar de uma interface acessível.

### Exemplos:

**Pessoa 1 — Sol forte**

> Está caminhando pela rua e precisa consultar uma informação no celular, mas a luz do sol dificulta a visualização.

**Pessoa 2 — Ônibus barulhento**

> Está no transporte público, sem fones de ouvido, com muitas pessoas conversando e veículos fazendo barulho.

**Pessoa 3 — Ambiente de estudo**

> Está tentando estudar em um local com muitos estímulos visuais e precisa de uma interface mais simples.

O SunView oferece ferramentas para essas situações.

---

# 🛠️ Tecnologias

O projeto foi desenvolvido utilizando:

* **HTML5**
* **Tailwind CSS**
* **JavaScript**
* **JavaScript DOM API**
* **Responsive Design**
* **Git e GitHub**
* **Vercel / GitHub Pages**

### Tailwind CSS

Utilizado para construir a interface e os estilos do projeto sem a necessidade de um arquivo CSS separado.

### JavaScript

Responsável pela lógica de acessibilidade e pelas mudanças dinâmicas da interface.

Exemplos:

* Ativação dos modos;
* Alteração de classes;
* Controle dos estados;
* Eventos de teclado;
* Adaptação da interface;
* Atualização dinâmica do conteúdo.

---

# 📂 Estrutura do projeto

```text
SunView/
│
├── index.html
│
├── README.md
│
└── assets/
    └── logo.png
```

---

# 🚀 Instalação

## 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/sunview.git
```

## 2. Entrar na pasta

```bash
cd sunview
```

## 3. Abrir o projeto

Como o projeto utiliza HTML, Tailwind via CDN e JavaScript, não é necessário instalar dependências.

Você pode abrir:

```text
index.html
```

diretamente no navegador.

Também é possível utilizar uma extensão como **Live Server** no Visual Studio Code.

---

# 💻 Como utilizar

Ao acessar o SunView, o usuário encontra a interface principal e as opções de acessibilidade.

### ☀️ Para utilizar em ambientes com muito sol:

1. Acesse o SunView;
2. Localize o **Modo Sol**;
3. Ative a função;
4. A interface será adaptada para melhorar a visualização;
5. Para voltar ao padrão, desative o modo.

### 🔊 Para utilizar em ambientes barulhentos:

1. Acesse o SunView;
2. Localize o **Modo Barulho + Concentração**;
3. Ative o modo;
4. A interface será simplificada;
5. Elementos que podem causar distração são reduzidos;
6. O conteúdo principal recebe maior destaque.

---

# 🎨 Identidade visual

O projeto utiliza uma identidade visual inspirada no **sol**, representada pela logo do SunView.

A proposta visual busca transmitir:

* ☀️ Luz;
* 👁️ Visibilidade;
* 🎯 Foco;
* ♿ Acessibilidade;
* 📱 Tecnologia;
* 🌐 Inclusão.

A logo é utilizada como elemento principal da identidade do projeto.

---

# 🧩 Acessibilidade e contexto

O projeto foi desenvolvido considerando o seguinte princípio:

> **Uma interface acessível deve considerar não apenas quem possui uma deficiência, mas também as situações em que qualquer pessoa pode encontrar uma barreira.**

O Sol pode dificultar a visão.

O barulho pode dificultar a concentração.

Um ambiente cheio de estímulos pode dificultar a leitura.

Uma limitação temporária pode impedir o uso convencional de um dispositivo.

O SunView busca apresentar uma solução simples para esses contextos.

---

# 📌 Requisito do projeto — Squad 4

O SunView foi desenvolvido para atender ao perfil:

### **Perfil Situacional — Foco: Restrições de Contexto**

**Problema proposto:**

> Acessibilidade também é para quem está sem fone de ouvido no ônibus barulhento, tentando ler o celular sob o sol forte da rua ou enfrentando alguma limitação temporária de interação.

O projeto escolheu trabalhar principalmente com:

### ☀️ Luz solar intensa

E expandiu a proposta para:

### 🔊 Ambientes barulhentos e concentração

---

# ⌨️ Acessibilidade por teclado

As funções do sistema devem estar disponíveis também por teclado.

Exemplos de comandos:

| Tecla         | Função                                     |
| ------------- | ------------------------------------------ |
| `Tab`         | Navegar entre elementos                    |
| `Shift + Tab` | Voltar para o elemento anterior            |
| `Enter`       | Ativar botão                               |
| `Espaço`      | Ativar controles                           |
| `Esc`         | Fechar/cancelar elementos quando aplicável |

Isso permite que usuários que não estejam utilizando mouse também consigam interagir com a aplicação.

---

# 🌐 Deploy

O projeto pode ser hospedado utilizando:

* **GitHub Pages**
* **Vercel**

Após o deploy, o projeto poderá ser acessado diretamente através de um navegador.

### URL do projeto

```text
https://SEU-PROJETO.vercel.app
```

Substitua pela URL real após realizar o deploy.

---

# 📊 Apresentação

A apresentação do projeto pode abordar:

1. O problema;
2. O conceito de acessibilidade situacional;
3. O perfil de usuário escolhido;
4. A situação do sol forte;
5. O Modo Sol;
6. O problema dos ambientes barulhentos;
7. O Modo Barulho + Concentração;
8. Demonstração do site;
9. Tecnologias utilizadas;
10. Benefícios para os usuários;
11. Testes realizados;
12. Conclusão.

---

# 📸 Demonstração

Para a entrega, recomenda-se adicionar ao README:

* Print da tela inicial;
* Print do Modo Sol ativado;
* Print do Modo Barulho + Concentração;
* Vídeo demonstrando a utilização;
* Link para o projeto publicado.

Exemplo:

```text
📹 Demonstração:
https://youtu.be/SEU-VIDEO
```

---

# 👥 Equipe

**Projeto:** SunView
**Squad:** 4

### Integrantes

* Nome do integrante 1
* Nome do integrante 2
* Nome do integrante 3
* Nome do integrante 4

### Orientação

**Professor Adriano**

### Instituição

**SENAI São Paulo**

---

# 📎 Links

### 🌐 Projeto publicado

```text
https://SEU-PROJETO.vercel.app
```

### 💻 GitHub

```text
https://github.com/SEU-USUARIO/sunview
```

### 🎨 Apresentação

```text
https://www.canva.com/SEU-LINK
```

### 💼 LinkedIn

```text
https://www.linkedin.com/posts/SEU-POST
```

---

# 📄 Licença

Este projeto foi desenvolvido para fins **educacionais**, como parte das atividades do **SENAI São Paulo**.

---

## ☀️ SunView

**Veja melhor. Concentre-se melhor. Adapte-se ao ambiente.**

> **Acessibilidade não é apenas adaptar a tecnologia para as pessoas. É fazer a tecnologia se adaptar às pessoas.**
