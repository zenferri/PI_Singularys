<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/singularys-logo-fundo-escuro-2166.png">
    <img src="./assets/singularys-logo-fundo-claro-2166.png" alt="Singularys." width="420">
  </picture>
</p>

<p align="center"><a href="https://mythos.singularys.net">https://mythos.singularys.net</a></p>

<p align="center"><strong>FATEC JAHU · Faculdade de Tecnologia de Jahu</strong></p>

<p align="center"><strong>Curso:</strong> Desenvolvimento de Software Multiplataforma · <strong>Turma:</strong> 2025.2</p>

<p align="center"><strong>Singularys: Portal de Contratação e Gestão de VPS</strong></p>

<p align="center"><strong>Versão 3.0 · 3º semestre (2026.2)</strong> · Última atualização: 30/11/2026</p>

<p align="center"><strong>Autor:</strong> José Augusto Zen Ferri</p>

| Semestre | Marco |
| --- | --- |
| 1º (2025.2) | Concepção: proposta, Canvas, protótipo no Figma, e primeira modelagem |
| 2º (2026.1) | Base funcional: cadastro, contas, planos, checkout simulado, painel administrativo, VPS com provisionamento **simulado** e modelo entidade-relacionamento |
| 3º (2026.2) | Operação real: VPS reais em datacenter próprio, banco não relacional (MongoDB), IHC com personas e MoLIC, evolução do design system, arquitetura distribuída, rede IPv6, assistente virtual com Inteligência Artificial e exportação de documentos em PDF |

<br>

## Sumário

- [Resumo](#resumo)
- [Abstract](#abstract)
- [1. Introdução](#1-introdução)
  - [Objetivos](#-objetivos)
  - [Metodologia](#-metodologia)
- [2. Requisitos](#2-requisitos)
  - [Requisitos funcionais](#-requisitos-funcionais)
  - [Requisitos não funcionais](#-requisitos-não-funcionais)
- [3. Modelo de casos de uso](#3-modelo-de-casos-de-uso)
- [4. Modelo do banco de dados](#4-modelo-do-banco-de-dados)
  - [Banco relacional](#banco-relacional)
  - [Banco não relacional - 3º semestre](#banco-não-relacional)
- [5. Banco de dados](#5-banco-de-dados)
- [6. Diagrama de classes](#6-diagrama-de-classes)
- [7. Estudo de viabilidade](#7-estudo-de-viabilidade)
- [8. Regras de negócio (Modelo canvas)](#8-regras-de-negócio-modelo-canvas)
- [9. Design](#9-design)
  - [Paleta de cor, tipografia e logo](#paleta-de-cor-tipografia-e-logo)
  - [Interação Humano-Computador 3º semestre](#interação-humano-computador-1)
  - [Wireframes e modelo de navegação - 3º semestre](#wireframes-e-modelo-de-navegação)
- [10. Protótipo](#10-protótipo)
- [11. Aplicação](#11-aplicação)
  - [Fluxo de contratação e provisionamento](#fluxo-de-contratação-e-provisionamento)
  - [Arquitetura técnica - 3º semestre](#arquitetura-técnica)
    - [SPA e frameworks - 3º semestre](#spa-e-frameworks)
  - [Funcionalidades implementadas - 3º semestre](#funcionalidades-implementadas)
    - [Contrato em PDF - 3º semestre](#contrato-em-pdf)
  - [Segurança e governança - 3º semestre](#segurança-e-governança)
  - [Evolução da implementação](#evolução-da-implementação)
  - [Convenções do projeto](#convenções-do-projeto)
- [12. Síntese do terceiro semestre](#12-síntese-do-terceiro-semestre)
- [13. Referências](#13-referências)

### Resumo

O Singularys é um portal web para contratação, configuração e gestão de servidores virtuais privados (VPS), desenvolvido para substituir um processo que, em provedores de menor porte, ainda depende de atendimento manual. O objetivo foi permitir que o cliente contrate e opere a própria VPS sem abrir chamado. O projeto seguiu uma metodologia incremental ao longo de três semestres: partiu de uma aplicação PHP em arquitetura MVC, com banco MariaDB e provisionamento simulado, e evoluiu para um núcleo que serve APIs, separado do portal público, do portal logado e do painel da equipe, com MongoDB para os dados em forma de documento e integração real com um cluster de virtualização. A interface foi projetada com mapas de empatia, personas, diagramas MoLIC e heurísticas de Nielsen, e a segurança tem como base a ISO/IEC 27017. Como resultado, a plataforma está em operação: a VPS é criada automaticamente, entregue apenas com IPv6 público e com tradução para IPv4 ligada pelo próprio cliente, e a infraestrutura detecta e corrige boa parte das próprias falhas; o pagamento ainda é simulado. O trabalho mostra que automatizar o ciclo de vida de uma VPS depende menos da integração com o hipervisor do que da base de negócio, arquitetura e confiabilidade construída antes dela.

**Palavras-chave:** VPS; computação em nuvem; arquitetura orientada a API; MongoDB; IPv6; Interação Humano-Computador.

### Abstract

Singularys is a web portal for purchasing, configuring and managing virtual private servers (VPS), developed to replace a process that, among smaller providers, still relies on manual support. The goal was to let customers purchase and operate their own VPS without opening a support ticket. The project followed an incremental methodology over three semesters: it started as a PHP application with an MVC architecture, a MariaDB database and simulated provisioning, and evolved into a core that serves APIs, separate from the public portal, the logged-in portal and the staff panel, with MongoDB for document-shaped data and real integration with a virtualization cluster. The interface was designed using empathy maps, personas, MoLIC diagrams and Nielsen's heuristics, and security is based on ISO/IEC 27017. As a result, the platform is in operation: the VPS is created automatically, delivered with a public IPv6 address only and with IPv4 translation enabled by the customer, and the infrastructure detects and repairs most of its own failures; payment is still simulated. The work shows that automating the VPS lifecycle depends less on integrating with the hypervisor than on the business, architecture and reliability foundation built before it.

**Keywords:** VPS; cloud computing; API-oriented architecture; MongoDB; IPv6; Human-Computer Interaction.

# 1. Introdução

O presente projeto tem como finalidade o desenvolvimento do **Singularys**, um portal web para contratação, configuração e gestão de servidores virtuais privados, também conhecidos como VPS (*Virtual Private Servers*). A proposta inicial do projeto. apresentada no primeiro semestre, nasceu da necessidade de modernizar o processo de contratação e entrega de máquinas virtuais, tradicionalmente dependente de atendimento manual, validações internas e configuração técnica realizada diretamente por operadores de infraestrutura.

No segundo semestre, o sistema tornou-se uma plataforma acadêmica de caráter funcional, estruturada em **PHP 8**, com arquitetura **MVC**, banco de dados **MariaDB**, camada de persistência com **PDO**, interface responsiva construída com **Bootstrap 5** e identidade visual baseada em **Design Tokens**. Passou a contemplar cadastro inicial simplificado, verificação de e-mail, cadastro completo de pessoa física ou jurídica, catálogo de planos VPS, carrinho, checkout com pagamento simulado, painel administrativo, controle de papéis e permissões, dashboard de máquinas virtuais e fluxo de configuração de VPS.

Do ponto de vista técnico, o Singularys foi modelado para preparar a integração com uma plataforma de virtualização, utilizando conceitos de virtualização, provisionamento e automação com **cloud-init**. Naquele estágio, o provisionamento era simulado de forma controlada, preservando a lógica de negócio e a rastreabilidade dos eventos, o que permitiu validar o fluxo principal do sistema dentro das limitações de prazo, escopo e ambiente acadêmico.

No terceiro semestre, essa integração deixou de ser planejada e passou a operar. A VPS é clonada de um template no cluster de virtualização, configurada por cloud-init e entregue com o primeiro boot concluído, e o cliente passa a operá-la pelo navegador: liga e desliga a máquina, abre o terminal, ajusta o firewall, instala aplicações Docker com um clique e alcança a internet IPv4 a partir de uma rede só IPv6. Para sustentar essa operação, o projeto incorporou um banco de dados não relacional (**MongoDB**), e a arquitetura MVC deu lugar a um **núcleo que serve APIs**, separado do portal público, do portal logado do cliente e do painel da equipe. Com a separação vieram outras tecnologias, como **Node.js**, **Express**, **Mongoose** e **React**, além de telas que se atualizam sem recarregar a página, um assistente virtual com Inteligência Artificial, a exportação do contrato em PDF e uma **arquitetura distribuída tolerante a falhas**. A interface, por sua vez, passou a ser projetada a partir de quem a usa, com mapas de empatia, personas, diagramas **MoLIC** e as heurísticas de Nielsen, sustentados por um design system próprio.

Assim, o projeto demonstra, de forma prática e documentada, a aplicação de conceitos de Engenharia de Software, modelagem de dados relacional e não relacional, arquitetura em camadas e distribuída, Interação Humano-Computador, controle de acesso e operação de infraestrutura virtualizada.

Chegar a esse ponto exigiu responder, desde o início, a uma pergunta que orientou cada decisão do projeto: como tirar a contratação e a operação de uma VPS das mãos de um operador e colocá-las nas mãos do próprio cliente, sem perder controle, segurança e rastreabilidade. É dela que parte o problema de pesquisa.

### Problema de pesquisa

A problemática enfrentada pelo projeto consiste na ausência de uma plataforma integrada que permita ao cliente contratar e configurar uma VPS de forma autônoma, ao mesmo tempo em que forneça ao provedor uma estrutura organizada para gerenciar contas, pedidos, pagamentos, planos e máquinas virtuais.

Diante disso, formula-se o seguinte problema de pesquisa:

**Como desenvolver um portal web, com arquitetura organizada e banco de dados relacional, capaz de centralizar o processo de contratação, configuração e gestão de VPS, preparando o sistema para futura integração com o ambiente de virtualização e automação de provisionamento?**

A resposta a esse problema exige não apenas a criação de telas ou formulários, mas a definição de uma arquitetura coerente, separação adequada de responsabilidades, modelagem de dados consistente, controle de acesso, tratamento seguro de credenciais, fluxo comercial rastreável e estrutura operacional compatível com o ciclo de vida de máquinas virtuais.

Com a integração realizada no terceiro semestre, o problema se ampliou. Já não bastava centralizar a contratação: era preciso operar VPS reais de forma autônoma, de modo que pessoas com níveis diferentes de conhecimento técnico conseguissem usar o servidor sem abrir chamado. Desse desdobramento nasceram as três frentes do semestre: a operação real da infraestrutura, um banco de dados não relacional para os dados que têm forma de documento e a Interação Humano-Computador como método para projetar a interface a partir de quem a usa.

### Justificativa

A proposta justifica-se pela necessidade de modernização do processo de contratação e entrega de infraestrutura virtualizada. Em um ambiente de mercado cada vez mais orientado à automação, sistemas capazes de oferecer autonomia ao cliente e rastreabilidade ao provedor tornam-se diferenciais competitivos relevantes.

Do ponto de vista acadêmico, o projeto permite aplicar, em um caso prático, conceitos centrais da Engenharia de Software, como levantamento de requisitos, modelagem de dados, arquitetura em camadas, separação de responsabilidades, desenvolvimento orientado a domínio, validação de fluxos, segurança de aplicação web e documentação técnica. O sistema também dialoga com temas atuais da computação, como computação em nuvem, virtualização, provisionamento de infraestrutura, automação e controle de acesso.

A escolha por PHP, MariaDB e Bootstrap também possui justificativa pedagógica e operacional. Essas tecnologias permitem implementação objetiva, são amplamente documentadas, possuem boa compatibilidade com ambientes de hospedagem tradicionais e favorecem a entrega de um protótipo funcional dentro do prazo acadêmico. Ao mesmo tempo, a adoção do padrão MVC e de práticas como PDO, *prepared statements*, *soft delete*, versionamento de schema e design system demonstra preocupação com qualidade, manutenção e evolução do software.

A justificativa ganhou, no terceiro semestre, também um argumento de mercado. Os endereços IPv4 são escassos e cada vez mais caros, enquanto o IPv6 oferece endereços públicos em abundância. Entregar VPS apenas com IPv6 público reduz esse custo, e os tradutores ligados pelo próprio painel garantem o acesso ao que ainda existe somente em IPv4.

### Referencial teórico

A fundamentação teórica do Singularys envolve diferentes áreas da computação aplicada. O projeto une conceitos de computação em nuvem, virtualização, provisionamento, arquitetura de software, segurança da informação, banco de dados relacional e desenvolvimento web. Esses elementos são necessários para compreender tanto o problema enfrentado quanto as escolhas técnicas realizadas durante a implementação.

#### Computação em Nuvem e IaaS

A computação em nuvem representa um modelo de disponibilização de recursos computacionais sob demanda, permitindo que servidores, redes, armazenamento e aplicações sejam acessados por meio da internet. O National Institute of Standards and Technology (NIST) define computação em nuvem como um modelo que possibilita acesso ubíquo, conveniente e sob demanda a um conjunto compartilhado de recursos computacionais configuráveis, que podem ser rapidamente provisionados e liberados com mínimo esforço de gerenciamento ou interação com o provedor de serviços.

Entre os modelos de serviço da computação em nuvem, destaca-se o **IaaS: Infrastructure as a Service**, no qual o cliente contrata infraestrutura virtualizada, como servidores, discos, redes e endereços IP. A VPS se enquadra nesse contexto por oferecer ao usuário um ambiente computacional isolado, com sistema operacional próprio e recursos definidos conforme o plano contratado.

O Singularys foi projetado dentro dessa lógica: o cliente não contrata apenas uma hospedagem estática, mas uma unidade de infraestrutura virtual que pode ser configurada, acompanhada e futuramente controlada pelo painel.

#### Virtualização

A virtualização permite executar múltiplas máquinas virtuais sobre o mesmo hardware físico, isolando sistemas operacionais e recursos computacionais. Essa tecnologia otimiza o uso de servidores, reduz custos e facilita a criação de ambientes independentes.

Quem a torna possível é o hipervisor, a camada de software que reparte o processador, a memória, o disco e a rede do servidor físico entre as máquinas virtuais, garantindo que uma não enxergue a outra. Em ambientes de provedores, os hipervisores são agrupados em clusters e controlados por uma API, o que permite criar, ligar, desligar e destruir máquinas virtuais de forma programática, sem intervenção manual.

#### Cloud-init e Provisionamento

O **cloud-init** é uma ferramenta utilizada para inicialização e configuração automática de instâncias em ambientes virtualizados ou de nuvem. Por meio dele, é possível definir hostname, usuário inicial, chaves SSH, rede, pacotes, scripts de inicialização e outras configurações da máquina virtual.

No contexto do Singularys, o cloud-init aparece como componente planejado para a automação do provisionamento das VPS. A ideia é que, após a contratação e configuração realizada pelo cliente, o sistema envie ao ambiente de virtualização os parâmetros necessários para criação de uma VM a partir de template previamente preparado.

Na versão do segundo semestre, o provisionamento era simulado, mas a modelagem do banco e o fluxo operacional já haviam sido estruturados para suportar essa evolução: o sistema registrava estado da máquina, distribuição Linux, hostname, usuário SSH, data center e eventos de provisionamento. Essa preparação permitiu que, no terceiro semestre, a simulação fosse substituída por chamadas reais à API de virtualização sem reescrever o fluxo.

#### Arquitetura MVC

O padrão **MVC: Model, View, Controller** organiza a aplicação em três responsabilidades principais. O Model representa dados e regras de negócio, a View representa a camada de apresentação e o Controller atua como intermediário entre a entrada do usuário, a lógica do sistema e a resposta apresentada.

No Singularys, essa arquitetura foi adotada no início do projeto para organizar o código e separar responsabilidades. Os Controllers recebem as requisições e coordenam os fluxos; os DAOs realizam acesso ao banco de dados; os Models representam entidades de domínio; as Views apresentam as telas; e a camada Core concentra recursos estruturais, como roteador, conexão e helpers.

Essa separação facilita manutenção, testes, expansão e compreensão do projeto por novos desenvolvedores.

#### Segurança, RBAC e LGPD

Sistemas que tratam dados cadastrais, autenticação e infraestrutura exigem atenção especial à segurança. O Singularys adota medidas como armazenamento de senhas por hash, uso de PDO com *prepared statements*, controle de sessão, validação de dados, restrição de rotas por whitelist e controle de acesso baseado em papéis.

O **RBAC: Role-Based Access Control** é um modelo de controle de acesso no qual permissões são atribuídas a papéis, e usuários recebem papéis conforme sua função no sistema. Essa abordagem evita que permissões sejam atribuídas diretamente de forma desorganizada e permite separar perfis como administrador, titular de conta e operador.

Além disso, o projeto considera princípios de proteção de dados pessoais compatíveis com a LGPD, como minimização, controle de acesso, rastreabilidade e preservação de histórico por meio de *soft delete* quando aplicável.

A evolução do projeto no terceiro semestre trouxe novas áreas ao referencial teórico.

#### Banco de dados orientado a documentos

Bancos não relacionais orientados a documentos, como o **MongoDB**, armazenam registros no formato JSON. Isso permite embutir em um único documento os dados que são lidos e gravados juntos, consultar por meio de *pipelines* de agregação e acelerar as buscas com índices. O modelo é adequado a dados de estrutura variável, que não se acomodam bem em tabelas com colunas fixas.

#### Interação Humano-Computador

O projeto da interface passou a se apoiar em quatro referências. O mapa de empatia organiza o que o usuário vê, ouve, pensa, sente e faz diante de uma situação. As personas (Cooper) representam segmentos de usuários em perfis concretos. A Engenharia Semiótica e a **MoLIC** (Barbosa e Silva) modelam a interação como uma conversa entre o usuário e o sistema. As **10 heurísticas de Nielsen** e os níveis visceral, comportamental e reflexivo do **design emocional de Norman** servem de critério para avaliar cada decisão de interface.

#### Segurança em serviços de nuvem

A **ISO/IEC 27017** estende a ISO/IEC 27002 com controles específicos para provedores de serviços em nuvem, como isolamento entre clientes, gestão de credenciais e monitoramento. Ela foi adotada como base estrutural de segurança do projeto.

#### IPv6 e tradução de endereços

Uma rede apenas IPv6 alcança a internet IPv4 por meio de tradução. O **NAT64**, com o **DNS64** (RFC 6146 e RFC 6147), traduz o acesso a destinos IPv4 chamados por nome, e o mecanismo **464XLAT**, com o **CLAT** (RFC 6877), traduz os endereços IPv4 escritos diretamente pelos programas.

#### Arquitetura orientada a API

Quando vários sistemas precisam dos mesmos dados, o MVC tradicional, em que o servidor processa a regra de negócio e também monta as telas, passa a acoplar o que deveria evoluir de forma independente. A alternativa é concentrar a regra de negócio num **back-end** que expõe uma **API** com contrato definido, e construir cada interface como um **front-end** separado, que só conversa com o back-end por essa API. A **SPA** (*Single Page Application*) é uma das formas de front-end: a página é carregada uma vez e passa a trocar apenas dados com o servidor.

#### Sistemas distribuídos

A operação de infraestrutura real exige tolerância a falhas. O projeto aplica filas confiáveis, nas quais um trabalho que falha volta a ser processado; sagas com compensação, que desfazem os passos já executados quando uma etapa falha; e reconciliação periódica entre as fontes de dados, que detecta divergências antes que elas afetem o cliente.

## • Objetivos

No segundo semestre, o objetivo geral do projeto foi desenvolver o **Singularys** como um portal web para contratação, configuração e gestão de servidores VPS, utilizando arquitetura MVC, banco de dados MariaDB e interface responsiva, com preparação técnica para futura integração a um ambiente de virtualização. Para alcançá-lo, foram definidos os seguintes objetivos específicos:

- Implementar cadastro inicial de usuários por e-mail e senha;
- Permitir verificação de e-mail por código de seis dígitos;
- Permitir cadastro completo de pessoa física e pessoa jurídica;
- Controlar unicidade de e-mail, CPF e CNPJ;
- Implementar autenticação e sessão de usuário;
- Permitir vínculo entre usuários e contas;
- Implementar controle de acesso baseado em papéis e permissões;
- Disponibilizar catálogo de planos VPS;
- Implementar carrinho e fluxo de checkout;
- Registrar pedidos e pagamentos;
- Criar máquina virtual em estado inicial de aguardando configuração;
- Permitir ao cliente configurar sistema operacional, hostname e usuário SSH;
- Registrar eventos de provisionamento;
- Disponibilizar dashboard do cliente;
- Disponibilizar painel administrativo;
- Organizar o projeto em arquitetura MVC;
- Utilizar PDO e *prepared statements* para acesso seguro ao banco de dados;
- Preparar o domínio operacional para integração futura com o ambiente de virtualização e cloud-init.

Cumprida essa preparação, o objetivo geral do terceiro semestre passou a ser **entregar a VPS pronta para uso, de maneira automática, e permitir que o cliente a opere sozinho pelo painel**. Aos objetivos anteriores somaram-se:

- Provisionar VPS reais a partir de templates com cloud-init;
- Permitir instalar aplicações Docker com um clique, cada uma com endereço HTTPS;
- Oferecer VPS e plataforma com IPv6 público e tradução para IPv4 ligada no painel;
- Oferecer terminal Linux no navegador e firewall visual por VPS;
- Guardar o catálogo de aplicações em banco não relacional, com revisões imutáveis;
- Gerar o contrato de prestação de serviço em PDF;
- Projetar a interface a partir de mapas de empatia, personas, diagramas MoLIC e heurísticas de Nielsen;
- Seguir a ISO/IEC 27017 como base de segurança;
- Oferecer suporte por assistente virtual com Inteligência Artificial.

## • Metodologia

O projeto seguiu uma metodologia incremental: em vez de construir o sistema inteiro de uma vez, cada etapa entregou uma parte funcionando, que serviu de base para a seguinte. Trata-se de uma pesquisa aplicada, porque busca resolver um problema prático, a contratação manual de VPS, e exploratória, porque o entendimento desse problema se aprofundou à medida que o sistema era construído. A ideia inicial era criar o servidor automaticamente logo após o pagamento; para chegar lá, foi preciso construir antes o cadastro, a contratação e a administração, uma etapa de cada vez.

A primeira etapa consistiu no levantamento dos requisitos e compreensão do problema. Foram identificados os atores principais, os fluxos de contratação, as informações cadastrais necessárias, as regras de vínculo entre usuários e contas, os requisitos de segurança e os elementos mínimos para representar uma máquina virtual no sistema.

Na segunda etapa, foi realizada a modelagem do banco de dados. O modelo evoluiu para uma estrutura organizada em três domínios: Administrativo, Comercial e Operacional. Essa separação permitiu tratar identidade e acesso, contratação e pagamento, bem como máquinas virtuais e eventos técnicos de forma independente, mas integrada.

A terceira etapa envolveu a definição da arquitetura da aplicação. Optou-se pelo padrão MVC, com uso de PHP 8, MariaDB, PDO, Bootstrap 5 e JavaScript. A aplicação foi estruturada em Controllers, DAOs, Models, Views, Core e Services, permitindo maior clareza entre regras de negócio, persistência e apresentação.

A quarta etapa compreendeu a implementação dos fluxos principais: cadastro inicial, verificação de e-mail, cadastro completo PF/PJ, autenticação, catálogo de planos, carrinho, checkout, painel administrativo e dashboard de VPS. O provisionamento real foi substituído, nesta fase, por uma simulação transacional, suficiente para validar o fluxo operacional e preservar a rastreabilidade dos eventos.

A quinta etapa contemplou testes funcionais, ajustes de interface, validação da responsividade, refinamento do design system e documentação. A documentação acadêmica foi então atualizada para refletir o estado real da implementação, evitando divergência entre a proposta inicial e o sistema efetivamente desenvolvido.

No terceiro semestre, a metodologia manteve o caráter incremental, mas ganhou ciclos mais curtos, chamados de **anéis**. Cada anel fecha uma capacidade inteira do sistema, como a implantação real, as aplicações de um clique, a rede IPv6 ou o banco não relacional, do banco de dados à tela, com documentação e verificação no mesmo passo. Nenhuma entrega é considerada pronta sem verificação.

A arquitetura também mudou ao longo do caminho. O projeto começou com PHP, MVC e MariaDB, um conjunto adequado enquanto o sistema tinha um único público e uma única interface, montada pelo mesmo servidor que processava a regra de negócio. Entre agosto e setembro, duas coisas mudaram esse cenário: o MongoDB foi adotado para os dados com forma de documento, e a operação real criou novos consumidores dos mesmos dados, como o painel da equipe, o painel de monitoramento e o assistente virtual. O MVC deixou de atender, porque cada mudança numa tela passava a arriscar as outras. A decisão foi separar por completo o back-end do front-end: a regra de negócio e os dados ficaram num **núcleo** que serve **APIs**, e as interfaces passaram a ser sistemas independentes, consumidores desse núcleo: o **portal público**, o **portal logado** do cliente e o **painel da equipe**, cada um em seu próprio servidor. A separação abriu espaço para outras tecnologias onde o problema pedia, como Node.js com Express e Mongoose no assistente e React no painel de monitoramento, uma **SPA**.

A verificação é feita por **réguas** (`bin/checa_*`), scripts que conferem regras de negócio, segurança e interface antes de cada entrega; algumas sobem um navegador Chromium para medir a tela real. O desenvolvimento ocorre numa VM do datacenter próprio, e a produção roda em servidores separados por papel, publicada em `mythos.singularys.net`. As ferramentas de apoio são Git, GitHub e code-server, e cada entrega fica registrada, com data e commit, na linha do tempo do projeto.

O controle ágil das tarefas foi feito em um quadro do **Trello**, no estilo Kanban.

# 2. Requisitos

Os requisitos foram levantados no segundo semestre a partir do fluxo então implementado: entrada do usuário no sistema, contratação de plano, configuração da VPS e acompanhamento administrativo. No terceiro semestre, a lista foi mantida e continuada. Cada requisito conserva o código original, e os requisitos acrescentados seguem a numeração a partir do último código existente.

Todos os requisitos listados estão implementados. A coluna **Implementação** indica em que semestre cada um foi entregue e, para os do segundo semestre, o que foi ampliado no terceiro. A única ressalva é o pagamento, que continua simulado.

## • Requisitos funcionais

| Código | Requisito | Descrição | Implementação |
| --- | --- | --- | --- |
| RF01 | Criar conta | O sistema deve permitir que um novo usuário crie conta informando e-mail e senha. | Implementado no 2º semestre |
| RF02 | Verificar e-mail | O sistema deve permitir verificação de e-mail por código de seis dígitos, com validade limitada. | Implementado no 2º semestre; no 3º, a confirmação passou a ser obrigatória para acessar o painel |
| RF03 | Completar cadastro | O sistema deve permitir completar cadastro como pessoa física ou pessoa jurídica. | Implementado no 2º semestre |
| RF04 | Validar unicidade cadastral | O sistema deve impedir duplicidade de e-mail, CPF e CNPJ. | Implementado no 2º semestre |
| RF05 | Autenticar usuário | O sistema deve permitir login por e-mail e senha, com possibilidade de contexto de conta. | Implementado no 2º semestre; no 3º, ganhou segundo fator de autenticação, obrigatório para a equipe |
| RF06 | Gerenciar telefones | O sistema deve permitir adicionar e remover telefones vinculados à conta, respeitando limite de ativos. | Implementado no 2º semestre |
| RF07 | Gerenciar endereços | O sistema deve permitir adicionar, remover e definir endereços vinculados à conta. | Implementado no 2º semestre |
| RF08 | Listar planos VPS | O sistema deve exibir catálogo de planos disponíveis para contratação. | Implementado no 2º semestre; no 3º, os planos ganharam períodos de contratação |
| RF09 | Adicionar plano ao carrinho | O sistema deve permitir que o cliente selecione um plano e o mantenha em carrinho de sessão. | Implementado no 2º semestre |
| RF10 | Realizar checkout | O sistema deve permitir finalização da contratação com pagamento simulado. | Implementado no 2º semestre, com pagamento simulado |
| RF11 | Registrar pedido | O sistema deve registrar pedido associado à conta, ao plano e ao valor contratado. | Implementado no 2º semestre |
| RF12 | Registrar pagamento | O sistema deve registrar o pagamento associado ao pedido. | Implementado no 2º semestre |
| RF13 | Criar VM inicial | Após o pagamento, o sistema deve criar uma máquina virtual em estado aguardando configuração. | Implementado no 2º semestre |
| RF14 | Configurar VPS | O sistema deve permitir escolher sistema operacional, hostname e usuário SSH. | Implementado no 2º semestre; no 3º, o cliente escolhe a distribuição, a opção Docker, o nome e a senha de acesso, que nunca é gravada |
| RF15 | Concluir configuração | O sistema deve permitir concluir a configuração e simular o provisionamento da máquina. | Implementado no 2º semestre de forma simulada; no 3º, o provisionamento passou a ser real |
| RF16 | Exibir dashboard de VPS | O sistema deve apresentar as máquinas virtuais contratadas e seu estado atual. | Implementado no 2º semestre; no 3º, o estado é atualizado na tela, sem recarregar a página |
| RF17 | Exibir painel administrativo | O sistema deve permitir administração de contas, usuários, planos, pedidos e pagamentos. | Implementado no 2º semestre; no 3º, o painel passou a ser um sistema separado do portal do cliente |
| RF18 | Controlar permissões | O sistema deve controlar acesso por papéis e permissões. | Implementado no 2º semestre; no 3º, a equipe ganhou perfis com capacidades, separados dos clientes |
| RF19 | Registrar eventos de provisionamento | O sistema deve registrar eventos técnicos associados ao ciclo de vida da VM. | Implementado no 2º semestre; no 3º, toda ação sobre a VPS virou uma operação rastreável, exibida em etapas |
| RF20 | Recuperar senha | O sistema deve possuir estrutura preparada para recuperação de senha. | Implementado no 3º semestre (previsto no 2º) |
| RF21 | Operar a energia da VPS | O sistema deve permitir ligar, desligar e reiniciar a VPS pelo navegador. | Implementado no 3º semestre (novo) |
| RF22 | Destruir e recriar a VPS | O sistema deve permitir destruir a VPS e recriá-la, mantendo o endereço IP e o prazo contratado. | Implementado no 3º semestre (novo) |
| RF23 | Oferecer terminal no navegador | O sistema deve oferecer acesso ao terminal Linux da VPS pelo navegador. | Implementado no 3º semestre (novo) |
| RF24 | Oferecer tradutores de rede | O sistema deve permitir ligar o Gateway 64 e o tradutor local (CLAT) com um clique. | Implementado no 3º semestre (novo) |
| RF25 | Gerenciar o firewall da VPS | O sistema deve permitir abrir e fechar portas da VPS por uma interface visual. | Implementado no 3º semestre (novo) |
| RF26 | Instalar aplicações | O sistema deve oferecer um catálogo de aplicações Docker instaláveis com um clique, cada uma com endereço próprio. | Implementado no 3º semestre (novo) |
| RF27 | Renovar e trocar de plano | O sistema deve permitir renovar o prazo e trocar de plano pela plataforma. | Implementado no 3º semestre (novo) |
| RF28 | Gerar o contrato em PDF | O sistema deve permitir ao titular baixar o contrato de prestação de serviço da própria conta. | Implementado no 3º semestre (novo) |
| RF29 | Conversar com o assistente virtual | O sistema deve oferecer um assistente virtual na landpage e no painel. | Implementado no 3º semestre (previsto no 2º como a assistente "Ava") |
| RF30 | Publicar revisão do catálogo | O sistema deve permitir à equipe gravar e publicar revisões das aplicações do catálogo. | Implementado no 3º semestre (novo) |

## • Requisitos não funcionais

| Código | Categoria | Descrição | Implementação |
| --- | --- | --- | --- |
| RNF01 | Arquitetura | O sistema deve utilizar padrão MVC para separação de responsabilidades. | Implementado no 2º semestre; no 3º, o MVC deu lugar a um núcleo que serve APIs, separado das interfaces |
| RNF02 | Segurança | O sistema deve armazenar senhas utilizando hash seguro. | Implementado no 2º semestre |
| RNF03 | Segurança | O acesso ao banco deve utilizar PDO e *prepared statements*. | Implementado no 2º semestre |
| RNF04 | Segurança | O sistema deve utilizar controle de acesso baseado em papéis. | Implementado no 2º semestre; no 3º, a equipe passou a ser autorizada por capacidade |
| RNF05 | Integridade | O banco deve preservar integridade referencial por chaves primárias, estrangeiras e únicas. | Implementado no 2º semestre |
| RNF06 | Integridade | Exclusões críticas devem ser tratadas por *soft delete* ou revogação lógica. | Implementado no 2º semestre |
| RNF07 | Usabilidade | A interface deve ser responsiva e compatível com desktop, tablet e mobile. | Implementado no 2º semestre |
| RNF08 | Usabilidade | O sistema deve utilizar máscaras e validações para melhorar a entrada de dados. | Implementado no 2º semestre |
| RNF09 | Manutenibilidade | O schema do banco deve ser versionado e nunca sobrescrito sem controle. | Implementado no 2º semestre |
| RNF10 | Auditabilidade | O sistema deve manter registros de criação, alteração e eventos operacionais. | Implementado no 2º semestre; no 3º, cada ação passou a ser auditada com ator, alvo e IP |
| RNF11 | Portabilidade | A aplicação deve funcionar em ambiente PHP 8 e MariaDB. | Implementado no 2º semestre; no 3º, somaram-se MongoDB e Node.js |
| RNF12 | Evolutividade | A modelagem deve permitir futura integração com a API de virtualização. | Implementado no 3º semestre (previsto no 2º): a integração está em operação |
| RNF13 | Segurança Operacional | Credenciais sensíveis de VM não devem ser persistidas de forma insegura. | Implementado no 2º semestre; no 3º, a senha da VPS deixou de ser gravada |
| RNF14 | Padronização Visual | A identidade visual deve ser centralizada por Design Tokens. | Implementado no 2º semestre; no 3º, virou design system próprio, com escala tipográfica fixa |
| RNF15 | Segurança | O sistema deve seguir a ISO/IEC 27017 como base de segurança. | Implementado no 3º semestre (novo) |
| RNF16 | Isolamento | O firewall de cada VPS deve nascer fechado por padrão, com isolamento entre clientes. | Implementado no 3º semestre (novo) |
| RNF17 | Confiabilidade | Se um passo da implantação falha, o que já foi feito deve ser desfeito. | Implementado no 3º semestre (novo) |
| RNF18 | Desempenho | Operações demoradas devem rodar em segundo plano, em paralelo entre VPS diferentes. | Implementado no 3º semestre (novo) |
| RNF19 | Observabilidade | Falhas graves da operação devem gerar alerta para a equipe. | Implementado no 3º semestre (novo) |
| RNF20 | Usabilidade | A interface deve ser avaliada pelas heurísticas de Nielsen. | Implementado no 3º semestre (novo) |
| RNF21 | Interatividade | As telas de operação da VPS devem se atualizar sem recarregar a página. | Implementado no 3º semestre (novo) |
| RNF22 | Sigilo da infraestrutura | Nenhum texto lido pelo cliente deve citar tecnologia interna da plataforma. | Implementado no 3º semestre (novo) |
| RNF23 | Interoperabilidade | As interfaces devem consumir o núcleo por uma API própria, com respostas de erro padronizadas (Problem Details, RFC 9457). | Implementado no 3º semestre (novo) |

# 3. Modelo de casos de uso

O modelo de casos de uso foi elaborado no segundo semestre. Ele reúne cinco atores (Cliente, Administrador, Sistema de Pagamento simulado, Ambiente de Virtualização e Worker Assíncrono) e treze casos de uso, de UC01 a UC13, que vão do cadastro do cliente à consulta de eventos operacionais.

![Diagrama de casos de uso](./assets/casos_de_uso.webp)

No terceiro semestre, três desses casos de uso mudaram de natureza. O UC08, *Processar provisionamento*, deixou de ser simulado: o Ambiente de Virtualização passou a executar de verdade, e o Worker Assíncrono, a implantar a VPS a partir de uma fila. O UC10, *Administrar plataforma*, saiu do portal do cliente e passou para um painel da equipe, em outro servidor. O UC12, *Recuperar senha*, foi implementado por completo. A operação real trouxe ainda dez casos de uso novos:

| Código | Caso de uso | Ator |
| --- | --- | --- |
| UC14 | Operar a energia da VPS (ligar, desligar, reiniciar) | Cliente |
| UC15 | Abrir o terminal no navegador | Cliente |
| UC16 | Instalar aplicação do catálogo | Cliente, Worker |
| UC17 | Ligar tradutores de rede e abrir portas no firewall | Cliente |
| UC18 | Destruir e recriar a VPS, mantendo IP e prazo | Cliente |
| UC19 | Renovar ou trocar de plano | Cliente |
| UC20 | Baixar o contrato em PDF | Cliente |
| UC21 | Conversar com o assistente virtual | Cliente, visitante |
| UC22 | Publicar revisão do catálogo de aplicações | Equipe |
| UC23 | Conferir a consistência entre banco e datacenter | Reconciliador (sistema) |

> **\[Inserir\]** o diagrama de casos de uso atualizado com UC14 a UC23, salvo como `./assets/casos_de_uso_3sem.png`.

# 4. Modelo do banco de dados

## Banco relacional

**Modelo conceitual:**

![Modelo conceitual](./assets/modelo_conceitual.webp)

O modelo de dados do Singularys foi estruturado em três domínios principais: **Administrativo**, **Comercial** e **Operacional**. Essa organização torna a leitura do banco mais clara e facilita a evolução do sistema.

#### Domínio Administrativo

O domínio administrativo concentra as entidades relacionadas à identidade, cadastro e controle de acesso. Ele responde a perguntas como: quem é o usuário, a qual conta ele pertence, qual é seu papel, quais dados cadastrais estão vinculados à conta e quais permissões ele possui.

| Tabela | Finalidade |
| --- | --- |
| `usuarios` | Armazena dados de login, e-mail, senha e situação do usuário |
| `tokens_verificacao_email` | Armazena códigos de verificação de e-mail |
| `tokens_reset_senha` | Armazena códigos de recuperação de senha |
| `contas` | Representa a conta-cliente, que pode ser PF ou PJ |
| `pessoas_fisicas` | Armazena dados específicos de titulares pessoa física |
| `pessoas_juridicas` | Armazena dados específicos de titulares pessoa jurídica e representante legal |
| `enderecos` | Armazena endereços deduplicados |
| `contas_enderecos` | Vincula contas a endereços, com papel e soft delete |
| `telefones` | Armazena telefones deduplicados |
| `contas_telefones` | Vincula contas a telefones, com limite de ativos e soft delete |
| `papeis` | Define papéis de acesso |
| `permissoes` | Define permissões do sistema |
| `papeis_permissoes` | Relaciona papéis e permissões |
| `usuarios_contas` | Relaciona usuários, contas e papéis |

A entidade `usuarios` não se confunde com a entidade `contas`. Um usuário representa a pessoa que acessa o sistema por login e senha. A conta representa a unidade comercial que contrata serviços. Essa separação permite que uma conta tenha mais de um usuário, como titular e operador, e que as permissões sejam controladas por vínculo.

#### Domínio Comercial

O domínio comercial representa o processo de contratação. Ele contém planos, pedidos e pagamentos, permitindo registrar o caminho entre a escolha do plano e a geração da VPS.

| Tabela | Finalidade |
| --- | --- |
| `planos_vps` | Catálogo de planos disponíveis |
| `pedidos` | Registro da contratação realizada pela conta |
| `pagamentos` | Registro da tentativa ou confirmação de pagamento |

A tabela `planos_vps` armazena as especificações comerciais do produto, como CPU, memória, armazenamento e preço. A tabela `pedidos` registra a intenção de contratação e o valor total. A tabela `pagamentos` registra a situação financeira associada ao pedido.

#### Domínio Operacional

O domínio operacional representa a camada técnica da VPS. Ele registra máquinas virtuais, sistemas operacionais disponíveis, data centers, solicitações e eventos de provisionamento.

| Tabela | Finalidade |
| --- | --- |
| `sabores_linux` | Catálogo de sistemas operacionais disponíveis |
| `data_centers` | Catálogo de localidades de infraestrutura |
| `maquinas_virtuais` | Representa a VPS criada a partir de um pedido pago |
| `provisionamento_solicitacoes` | Registra solicitação de provisionamento da VM |
| `eventos_provisionamento` | Registra histórico técnico da VM |

A tabela `maquinas_virtuais` é o elo entre o domínio comercial e o operacional. Ela representa a entrega técnica decorrente de um pedido pago. Inicialmente, a VM nasce em estado "Aguardando Configuração". Depois que o cliente define os parâmetros operacionais, o sistema registra a solicitação de provisionamento e atualiza o ciclo de vida da máquina.

#### Diagrama ER

![Diagrama ER do banco Singularys](./assets/db_singularys.jpeg)

No terceiro semestre, o modelo relacional continuou evoluindo de forma incremental, da versão v22 à v89 do schema. Cada versão acrescenta o que a anterior não previa, sem reescrevê-la. Os principais marcos foram:

| Versões | O que trouxe |
| --- | --- |
| v22 a v26 | VM real ligada à conta, cloud-init, pool de IPs (`pool_ips`), vários nodes e progresso real da implantação |
| v27 a v36 | Marketplace de aplicações (`mkt_*`), rede isolada das VPS e rotas por endereço (`vps_proxy_routes`) |
| v37 a v49 | Segurança (sessões, segundo fator, proteção do terminal), ator "sistema" na auditoria, períodos de plano, aviso de vencimento e suspensão |
| v50 a v53 | **Saga de operações** (`operations`, `operation_eventos`) e caixa de saída (`outbox`) |
| v54 a v68 | API própria, tokens de aplicativo, sessões no banco, perfis de equipe; `provisionamento_solicitacoes` saiu, substituída pela saga |
| v69 a v84 | Toda ação na VPS vira operação rastreável; o compose das aplicações sai do MariaDB e vai para o MongoDB; relatórios do reconciliador e notificações |
| v85 a v89 | Fábrica de templates e `termos_aceites`, para o contrato em PDF |

> **\[Inserir\]** o DER atualizado (v89), salvo como `./assets/der_v89.png`.

## Banco não relacional

O **MongoDB** entrou em setembro de 2026, ao lado do MariaDB, para os dados que têm forma de documento. O MariaDB continua sendo a fonte de verdade de contas, planos, pedidos e VPS.

**Modelo conceitual.** Duas bases, cada uma com um motivo para ser documento:

- **Catálogo de aplicações (`catalogo_mythos`).** O arquivo de instalação (compose) de cada aplicação Docker é um texto grande com um manifest de forma variável (portas, campos, ações). Cada gravação vira uma **revisão imutável**; editar cria a próxima. Quem instalou ontem continua preso à revisão de ontem, então uma atualização no catálogo não quebra quem já instalou. Até setembro esse compose era um arquivo no disco, que podia ser sobrescrito; a revisão imutável eliminou esse risco.
- **Conversas do assistente (`singularys_ai`).** A conversa é sempre lida e gravada inteira, então as mensagens ficam **embutidas** no documento (relação 1 para N dentro dele).

**Modelo lógico (coleções e documentos):**

![Coleções do MongoDB](./assets/mongodb_colecoes.png)

**Modelo físico:** MongoDB num servidor de banco dedicado, ao lado do MariaDB, com os índices descritos na seção 5.

# 5. Banco de dados

No segundo semestre, a persistência se apoiava em um único banco, o MariaDB, acessado por PDO com *prepared statements*, com schema versionado e seeds de teste acompanhando cada versão. A política de integridade evitava exclusões em cascata, preferindo *soft delete* ou revogação lógica. No terceiro semestre, cada tipo de dado passou a ficar no banco mais adequado a ele:

| Banco | Papel |
| --- | --- |
| **MariaDB** | Fonte de verdade relacional, schema versionado |
| **MongoDB** (novo) | Catálogo de aplicações e conversas do assistente |
| **Redis** | Filas de trabalho (implantação, aplicações, e-mail, operações) e cache |
| **InfluxDB** | Métricas de uso das VPS (CPU, memória, disco, rede) |

### Aggregation

O MariaDB e o MongoDB guardam, cada um, uma parte da informação sobre as aplicações do catálogo: o MariaDB registra qual revisão do arquivo de instalação cada aplicação deve usar, e o MongoDB guarda as revisões propriamente ditas. Como duas bases que descrevem o mesmo fato podem divergir, uma rotina de verificação, executada periodicamente, confere se as duas continuam de acordo.

Na primeira versão, essa rotina consultava o MongoDB três vezes para cada aplicação: para saber se a revisão indicada pelo MariaDB existe, qual revisão está em vigor e qual é a assinatura (*checksum*) dela. Com onze aplicações no catálogo, eram 33 consultas a cada execução, e esse número crescia junto com o catálogo.

A solução foi reescrever a verificação como uma *aggregation*, recurso do MongoDB que encadeia etapas de processamento dentro do próprio banco e devolve o resultado pronto. A lista de aplicações vinda do MariaDB entra na primeira etapa (`$documents`); três junções (`$lookup`) buscam, nas coleções do catálogo, a revisão indicada, a revisão em vigor e a assinatura desta; e uma etapa final (`$project`) monta uma linha de resposta por aplicação. As 33 consultas passaram a ser uma só, qualquer que seja o tamanho do catálogo, e o tempo de resposta caiu de 5,7 ms para 2,4 ms, com resultados idênticos aos da versão anterior. Se a consulta falhar, a rotina registra que o banco não respondeu, em vez de acusar as aplicações de inconsistência.

### Índices

Os índices foram definidos a partir das consultas que o sistema de fato executa, e não campo a campo. No catálogo, os dois índices únicos cumprem papel de integridade, além de desempenho: o índice em `app_slug`, `versao` e `revisao` é a segunda barreira contra duas gravações concorrentes que gerariam o mesmo número de revisão (a primeira é o contador atômico em `catalogo_contadores`), e o índice em `slug` garante um registro por aplicação. Os demais atendem a consultas recorrentes: o histórico de revisões, ordenado por data, e, nas conversas do assistente, a rotina que encerra conversas paradas e as listagens por conta e por origem.

| Coleção | Campos indexados | Finalidade |
| --- | --- | --- |
| `catalogo_revisoes` | `app_slug`, `versao` e `revisao` (**único**) | Impedir que duas gravações simultâneas gerem revisões com o mesmo número |
| `catalogo_revisoes` | `criado_em`, em ordem decrescente | Listar o histórico de revisões, das mais recentes para as mais antigas |
| `catalogo_apps` | `slug` (**único**) | Garantir um único registro por aplicação |
| `conversas` | `situacao` e `atualizadoEm` | Localizar conversas em andamento que ficaram sem atividade |
| `conversas` | `contaId` e `inicio`; `origem` e `inicio` | Listar as conversas de uma conta ou de uma origem, das mais recentes para as mais antigas |

A coleção `catalogo_vigente` dispensa índice adicional, pois é consultada sempre pelo `_id`. Os índices do catálogo são criados de forma idempotente durante a implantação.

# 6. Diagrama de classes

O diagrama de classes representa a visão orientada a objetos do Singularys. Diferentemente do DER, que descreve tabelas, chaves e relacionamentos de banco de dados, o diagrama de classes apresenta os principais objetos da aplicação, seus atributos, métodos e dependências.

Na versão do segundo semestre, a modelagem de classes precisa refletir não apenas as entidades de domínio, mas também a arquitetura MVC utilizada na implementação. Por isso, o diagrama combina classes de controle, persistência, domínio e serviços. Essa abordagem é adequada ao estágio acadêmico do projeto porque permite visualizar como a requisição percorre a aplicação.

#### Diagrama de Classes

![Diagrama de Classes](./assets/diagramaClasses.png)

#### Explicação do Diagrama de Classes

#### Leitura do Diagrama de Classes

A leitura do diagrama começa pela classe `Usuario`, que representa a pessoa que acessa o sistema. Essa classe concentra informações essenciais de identificação e autenticação, como nome, e-mail, senha protegida por hash, telefone, situação de ativação e datas de criação e atualização. Seus métodos indicam comportamentos gerais esperados no sistema, como realizar login, encerrar sessão, realizar pedido e iniciar uma conversa com a assistente virtual. Dessa forma, o usuário aparece como ponto de partida das principais interações do portal.

O controle de permissões é representado pelas classes `Papel` e `UsuarioPapel`. A classe `Papel` define os perfis de acesso existentes no sistema, enquanto `UsuarioPapel` funciona como classe associativa entre usuários e papéis. Essa estrutura permite que um mesmo usuário possua diferentes níveis de permissão, conforme sua função dentro da plataforma. A relação entre essas classes demonstra a adoção de um modelo flexível de controle de acesso, adequado para diferenciar clientes, operadores e administradores.

A classe `Plano` representa os produtos oferecidos pela plataforma, isto é, os planos de VPS disponíveis para contratação. Ela reúne informações como nome, quantidade de CPU, memória RAM, armazenamento, preço e situação de ativação. Seus métodos indicam operações administrativas básicas, como ativar, desativar e alterar o preço de um plano. Essa classe se relaciona diretamente com `Pedido`, pois cada contratação realizada pelo usuário deve estar vinculada a um plano previamente cadastrado.

A classe `Pedido` representa a solicitação de contratação feita pelo usuário. Ela armazena o status do pedido, o valor da contratação e as datas de criação e atualização. Seus métodos indicam comportamentos como criar pedido, cancelar pedido e atualizar status. O relacionamento entre `Usuario` e `Pedido` demonstra que um usuário pode realizar várias contratações ao longo do tempo. Já o relacionamento entre `Plano` e `Pedido` indica que cada pedido está associado a um plano contratado.

A classe `Pagamento` representa a etapa financeira do processo. Ela contém dados como meio de pagamento, status, identificação da transação no gateway, chave de idempotência, valor e data de confirmação. A presença da chave de idempotência é relevante porque demonstra preocupação com segurança e confiabilidade no processamento financeiro, evitando que uma mesma transação seja processada mais de uma vez em caso de repetição de eventos ou falhas de comunicação. O relacionamento entre `Pedido` e `Pagamento` indica que cada pedido gera um pagamento correspondente.

Após a contratação e confirmação do pagamento, o sistema passa ao domínio operacional, representado principalmente pela classe `MaquinaVirtual`. Essa classe reúne os dados técnicos da VPS, como identificador no ambiente de virtualização, nó do servidor, hostname, endereço IP, status, quantidade de CPU, memória, disco e modelo utilizado para criação. Seus métodos representam ações do ciclo de vida da máquina virtual, como ligar, desligar, reiniciar e provisionar. Assim, a classe `MaquinaVirtual` sintetiza a entrega técnica do serviço contratado pelo cliente.

A classe `Credencial` representa os dados de acesso associados à máquina virtual. Ela possui informações como usuário da VM, senha protegida por hash, tipo de hash utilizado e data de criação. Seus métodos indicam comportamentos como gerar credenciais e alterar senha. O relacionamento entre `MaquinaVirtual` e `Credencial` demonstra que uma máquina pode possuir credenciais associadas para permitir o acesso controlado ao ambiente provisionado.

A classe `EventoProvisionamento` registra os acontecimentos técnicos relacionados ao processo de criação e configuração da máquina virtual. Ela contém tipo, status, mensagem e data de criação do evento. Essa estrutura é importante para rastreabilidade, auditoria e diagnóstico de falhas, pois permite acompanhar as etapas executadas durante o provisionamento. O relacionamento entre `Pedido` e `EventoProvisionamento` indica que os eventos técnicos podem ser acompanhados a partir da contratação que originou o processo.

A classe `LogAuditoria` representa o registro das ações relevantes realizadas dentro do sistema. Ela armazena a ação executada, sua descrição, endereço IP, agente de usuário e data de criação. O relacionamento com `Usuario` demonstra que as operações importantes podem ser vinculadas ao usuário responsável, contribuindo para segurança, governança e controle administrativo da aplicação.

A classe `FilaTarefa` representa o processamento assíncrono de tarefas. Ela contém informações como tipo da tarefa, dados em formato JSON, status, número de tentativas, eventual erro e data de criação. Seus métodos indicam a possibilidade de adicionar tarefas à fila, executá-las e reprocessá-las em caso de falha. Conceitualmente, essa classe é relevante porque certas operações, como provisionamento de máquinas virtuais ou integrações externas, podem ser demoradas e não devem bloquear a navegação do usuário no portal.

O diagrama também contempla o módulo de interação com a assistente virtual, a ser implementado no sprint 3, representado pelas classes `Conversa`, `Mensagem` e `FeedbackIA`. A classe `Conversa` representa uma sessão de atendimento iniciada pelo usuário. A classe `Mensagem` registra as mensagens trocadas durante essa conversa, indicando remetente, conteúdo e data de criação. A classe `FeedbackIA`, por sua vez, permite registrar uma avaliação da interação, com nota e comentário. Esse conjunto demonstra a possibilidade de evolução do sistema para incorporar atendimento inteligente e coleta de feedback dos usuários.

Por fim, a classe `Token` representa códigos ou identificadores temporários utilizados em fluxos de segurança, como verificação de e-mail, recuperação de senha ou validação de ações específicas. Ela possui token protegido por hash, data de expiração e data de criação, além de métodos para gerar, validar e revogar tokens. O relacionamento entre `Usuario` e `Token` indica que cada usuário pode possuir múltiplos tokens ao longo do tempo, conforme as operações de segurança realizadas.

Em síntese, o diagrama demonstra que o Singularys foi modelado a partir de três grandes domínios. O primeiro é o domínio administrativo, composto por usuários, papéis, tokens e logs de auditoria. O segundo é o domínio comercial, formado por planos, pedidos e pagamentos. O terceiro é o domínio operacional, composto por máquinas virtuais, credenciais, eventos de provisionamento e tarefas assíncronas. Além disso, o modelo prevê um domínio complementar de interação inteligente, representado pelas conversas, mensagens e feedbacks da assistente virtual.

Essa organização permite compreender o funcionamento geral do sistema sem expor detalhes sensíveis da implementação. O usuário acessa o portal, possui permissões, escolhe um plano, realiza um pedido, efetua o pagamento e, a partir disso, o sistema registra a máquina virtual e os eventos de provisionamento. Paralelamente, logs, tokens e filas de tarefas oferecem suporte à segurança, auditoria e confiabilidade da aplicação. Portanto, o diagrama cumpre o papel de representar a arquitetura conceitual do Singularys de forma clara, segura e adequada ao contexto acadêmico.

No terceiro semestre, a implementação confirmou parte do que o diagrama previa e corrigiu outra parte. A tabela compara cada classe prevista com a forma que ela assumiu no sistema em operação:

| Classe prevista | Como evoluiu |
| --- | --- |
| `FilaTarefa` | Virou filas no Redis com *workers* em paralelo e a **saga de operações** (`operations`), com compensação quando um passo falha |
| `EventoProvisionamento` | Virou os eventos de cada operação (`operation_eventos`), mostrados ao cliente como etapas |
| `Credencial` | **Mudou de rumo:** a senha da VPS nunca é gravada |
| `Conversa`, `Mensagem`, `FeedbackIA` | Realizadas no **MongoDB**, com a mensagem embutida na conversa (modelo de documento em vez de classes relacionais) |
| `LogAuditoria` | Ganhou ator provado, IP real e anonimização na purga de conta |
| `UsuarioPapel` | Evoluiu para perfis de equipe com capacidades, separados dos clientes |

A arquitetura também ganhou camadas que o diagrama não representava. Os **Services** passaram a concentrar a regra de negócio, como `PdfService`, `TermosService`, `MarketplaceService` e `EnergiaVpsService`, e toda escrita no datacenter passou a atravessar uma interface de agente, `OrchestratorAgentInterface`, que separa a decisão de negócio da execução na infraestrutura.

**\[Inserir\]** o diagrama de classes atualizado, salvo como `./assets/diagrama_classes_3sem.png`.

# 7. Estudo de viabilidade

No segundo semestre, a implementação do Singularys foi analisada sob quatro perspectivas principais: técnica, operacional, financeira e de mercado. Essa análise permite demonstrar que o projeto é viável tanto como atividade acadêmica quanto como base para evolução futura em ambiente real.

#### Viabilidade Técnica

A solução demonstra viabilidade técnica porque utiliza tecnologias consolidadas, documentadas e compatíveis com ambientes de hospedagem tradicionais. O uso de **PHP 8** permite desenvolvimento web com baixa complexidade de implantação. O **MariaDB** oferece persistência relacional robusta e adequada à modelagem do sistema. O **PDO** fornece uma camada segura de acesso ao banco de dados, enquanto o **Bootstrap 5** permite construção de interface responsiva com agilidade.

A escolha do padrão **MVC** reforça a manutenibilidade da aplicação, separando responsabilidades entre controle, apresentação, persistência e domínio. A estrutura também é compatível com evolução futura para serviços externos, como integração com gateway de pagamento real, API de virtualização e assistente de IA.

A infraestrutura planejada, com virtualização e **cloud-init**, também é tecnicamente viável. As plataformas de virtualização oferecem API para criação e gerenciamento de VMs, enquanto o cloud-init permite parametrizar instâncias a partir de templates. Embora o provisionamento real ainda não estivesse automatizado naquela versão acadêmica, o domínio operacional foi modelado para suportar essa etapa.

#### Viabilidade Operacional

Do ponto de vista operacional, o Singularys reduz a dependência de controles manuais e distribui responsabilidades entre o cliente e a administração. O cliente passa a realizar cadastro, contratação e configuração inicial da VPS pelo próprio portal. A administração, por sua vez, conta com painel para consulta e gerenciamento de contas, planos, pedidos e pagamentos.

A estrutura em dashboards facilita o acompanhamento das máquinas virtuais e permite que o estado da VPS seja comunicado de forma clara ao usuário. Estados como "Aguardando Configuração", "Ligada" e "Desligada" contribuem para transparência operacional.

A adoção de eventos de provisionamento também favorece diagnóstico e auditoria, pois permite registrar cada etapa relevante do ciclo de vida da máquina virtual.

#### Viabilidade Financeira

O projeto é financeiramente viável porque utiliza tecnologias livres ou de baixo custo. PHP, MariaDB, Bootstrap, a plataforma de virtualização e o cloud-init podem ser utilizados sem custos diretos de licenciamento no contexto proposto. Além disso, o desenvolvimento acadêmico reduz custos de implantação inicial.

Em cenário real, a plataforma poderia reduzir tempo de atendimento, diminuir retrabalho administrativo e ampliar a capacidade de venda de VPS sem crescimento proporcional da equipe técnica. O modelo também permite expansão futura para planos recorrentes, upgrades, renovações automáticas e integração com gateways de pagamento.

#### Viabilidade de Mercado

Existe demanda consistente por VPS entre desenvolvedores, pequenas empresas, estudantes, agências, profissionais autônomos e negócios que necessitam hospedar aplicações, APIs, bancos de dados ou ambientes de teste. A possibilidade de contratar e configurar uma VPS por portal próprio aumenta a competitividade de provedores de menor porte.

O Singularys apresenta potencial de mercado por unir simplicidade de contratação, gestão centralizada e preparação para automação. Ainda que a versão atual seja acadêmica, o projeto demonstra um caminho realista para modernização de provedores que já possuem infraestrutura virtualizada, mas ainda dependem de processos comerciais e operacionais manuais.

No terceiro semestre, a análise pôde ser refeita com o sistema em operação. A viabilidade técnica deixou de ser hipótese: o datacenter está em funcionamento, a plataforma está no ar e cada VPS é conferida por dentro antes de chegar ao cliente. A viabilidade operacional se confirmou na prática, pois o cliente passou a fazer sozinho o que antes dependia da equipe: implantar o servidor, instalar aplicações, abrir portas, ligar os tradutores de rede e recomeçar do zero. Do ponto de vista financeiro, a base continua aberta, agora também com MongoDB, Node.js e Debian, e a entrega apenas com IPv6 público evita o custo crescente do IPv4. Quanto ao mercado, concorrentes como DigitalOcean, Hostinger, Locaweb e Magalu.cloud confirmam a demanda, e o diferencial do Singularys está na soma de aplicações prontas, IPv6 com tradutores no painel e um assistente que ensina a usar o servidor.

# 8. Regras de negócio (Modelo canvas)

O modelo de negócio foi estruturado com base na metodologia **Business Model Canvas**, desenvolvida por Osterwalder e Pigneur. O Canvas permite representar, em uma única visão, os principais elementos do empreendimento, como proposta de valor, segmentos de clientes, canais, relacionamento, fontes de receita, recursos-chave, atividades-chave, parcerias e estrutura de custos.

No contexto do Singularys, a proposta de valor está relacionada à oferta de contratação simplificada de VPS, com autonomia para o cliente e gestão centralizada para o provedor. O público-alvo inclui desenvolvedores, estudantes, pequenas empresas, profissionais de tecnologia, agências digitais e organizações que precisam de servidores virtuais com baixo atrito de contratação.

A imagem do Canvas deve permanecer vinculada ao arquivo original do projeto:

![Canvas de Modelo de Negócio](./assets/canvas.png)

No terceiro semestre, o Canvas passou a ser também o ponto de partida da Interação Humano-Computador: cada **segmento de clientes** deu origem a um mapa de empatia e a uma persona, apresentados na seção 9. Com o sistema em operação, consolidaram-se ainda as seguintes regras de negócio:

- A expiração da VPS é contada a partir do último pagamento; destruir e recriar a máquina é livre enquanto o prazo vale, e ela mantém o mesmo IP.
- Vencido o prazo, a VPS é suspensa, desligada e com os dados intactos, e depois excluída.
- O boot automático no servidor físico espelha o estado da VPS: uma máquina desligada pelo cliente não volta a ligar sozinha após um reinício do servidor.
- A troca de plano calcula o crédito proporcional, e o disco nunca encolhe.
- O aceite dos termos é gravado no cadastro, com o hash do texto aceito.

# 9. Design

## Paleta de cor, tipografia e logo

No segundo semestre, a identidade visual do projeto foi consolidada em um **Design System** baseado em tokens. Essa abordagem permite centralizar cores, espaçamentos, bordas, sombras e demais elementos visuais em arquivos reutilizáveis, reduzindo inconsistências entre as telas.

O front-end utiliza **Bootstrap 5** como base de responsividade e componentes, complementado por CSS próprio. O arquivo `tokens.css` concentra variáveis de marca, enquanto `app.css` aplica os estilos específicos do portal, como cards, formulários, botões, layout da área logada, elementos de dashboard e componentes visuais reutilizáveis.

A paleta original do projeto deve permanecer referenciada pelo arquivo:

![Paleta de Cores](./assets/paleta.png)

No terceiro semestre, o design system deixou de ser uma camada de estilo sobre o Bootstrap e tornou-se a gramática própria das telas. A evolução ocorreu em etapas:

| Quando | O que mudou |
| --- | --- |
| Junho | Estilo "Editorial": landpage sem Bootstrap, fontes Public Sans e Fraunces |
| Julho | **Operational Desire**: camada semântica de tokens (`--ink`, `--navy`) e componentes próprios com prefixo `od-`, que convivem com o Bootstrap sem colisão. O `app.css` e o Bootstrap deixam de ser a gramática das telas |
| Agosto | A landpage ganha sistema próprio; a **marca** passa a ser "Singularys" seguida de um **ponto azul** com brilho leve ("Quando falarem em VPS, a resposta é Singularys. Ponto.") |
| Outubro | **Escala tipográfica fixa**: título 26/600, bloco 16/600, texto 14, tabela 13, mono 13, ajuda 12, rótulo 11/600 em caixa alta, e nenhum tamanho fora dela. **Public Sans** para o que se lê, **JetBrains Mono** para o que se copia |
| Outubro | Gramática das telas do cliente: coluna de 720 px, listas agrupadas com edição no lugar e abas segmentadas. O **laranja** entra como cor de destaque, no máximo uma vez por tela |
| Novembro | Landpage animada "Universo" |

Regras que ficaram: azul é ação e laranja é destaque, um par que a maioria dos daltônicos distingue; os estados aparecem sempre com **cor e palavra** juntas (verde "Ativo", âmbar "Ativando…", vermelho "Erro"); todas as cores saem de um arquivo só.

![Identidade visual](./assets/identidade_visual.png)

## Interação Humano-Computador

No terceiro semestre, a IHC passou a ser requisito de projeto: toda interface considera **Interface, Interação e Affordance**, é avaliada pelas **heurísticas de Nielsen** e considera os níveis **visceral, comportamental e reflexivo** do design emocional de Norman. O caminho seguido foi: segmentos do Canvas → mapas de empatia → personas → diagramas MoLIC → requisitos → telas.

### Mapas de empatia

Cada segmento do Canvas ganhou um mapa de empatia (vê, ouve, pensa e sente, fala e faz, dores e ganhos) numa situação concreta de uso. Os registros são **hipóteses**, tiradas do Canvas e da construção do produto, e ainda precisam ser validados com entrevistas. Os nomes das personas foram revistos ao longo do semestre; aqui aparecem com os nomes finais.

![Mapa de empatia do Marcos](./assets/empatia_marcos.png)

![Mapa de empatia da Consuelo](./assets/empatia_consuelo.png)

![Mapa de empatia do Mévio](./assets/empatia_mevio.png)

### Personas

| Persona | Desejo | Dor |
| --- | --- | --- |
| **Marcos, 29**, desenvolvedor | Implantação rápida e VPS só com IPv6 | Configurar sozinho a saída para IPv4 |
| **Consuelo, 42**, dona de loja | O site da loja no ar, sem depender de ninguém | Termo técnico em toda tela |
| **Mévio, 20**, estudante | Aprender sem medo de errar | Apagar sem volta e perder o endereço do projeto |

![Personas](./assets/personas.png)

### Diagramas MoLIC (modelo de interação)

A **MoLIC** (*Modeling Language for Interaction as Conversation*) modela a interação como uma conversa entre o usuário (**u**) e o preposto do designer, que é o sistema (**d**). Cada persona ganhou o diagrama da conversa que resolve a sua dor, com as rupturas e a recuperação de erro.

![MoLIC do Marcos](./assets/molic_marcos.png)

![MoLIC da Consuelo](./assets/molic_consuelo.png)

![MoLIC do Mévio](./assets/molic_mevio.png)

### Heurísticas de Nielsen

| Heurística | Onde aparece no produto |
| --- | --- |
| Visibilidade do estado do sistema | Selos "Ativando…", "Ativo", "Erro"; a implantação mostra as quatro etapas em andamento |
| Correspondência com o mundo real | O cliente lê "VPS", "servidor", "rede", nunca o nome da tecnologia interna |
| Controle e liberdade | Destruir e recriar a VPS mantendo IP e prazo |
| Prevenção de erros | Destruir exige digitar o nome da VPS |
| Reconhecer, diagnosticar e recuperar erros | A mensagem diz o que não foi feito, se os dados estão seguros e o que fazer em seguida |
| Consistência e padrões | Uma escala tipográfica e um arquivo de cores para todas as telas |

O método também foi aplicado numa **avaliação heurística** completa como atividade da disciplina (seção de contato da página da disciplina, 16 problemas classificados por severidade).

### O resultado

Cada dor das personas virou uma função do painel:

![O resultado das personas](./assets/resultado_personas.png)

## Wireframes e modelo de navegação

No segundo semestre, o protótipo no Figma, apresentado na seção 10, cumpria o papel de wireframe. No terceiro semestre, os wireframes passaram a ser **mockups em HTML** navegáveis, produzidos antes de cada tela: são cerca de sessenta, entre telas do cliente, do painel da equipe, landpages, o contrato em A4 e componentes de interface. O modelo de navegação corresponde à lista fechada de rotas do portal (`config/rotas.php`): só existe a tela que está nela, e o mapa de rotas é mantido na documentação técnica.

**\[Inserir\]** um modelo de navegação em imagem, salvo como `./assets/modelo_navegacao.png`.

# 10. Protótipo

O protótipo visual desenvolvido no Figma no primeiro ciclo do projeto permanece como artefato de apoio à concepção da interface:

https://www.figma.com/proto/Pw26SgXljrD4fwjItDOrJI/Prot%C3%B3tipo-singularys?node-id=2053-101&t=Cx1jDxWT21nUT1KS-1

No terceiro semestre, o protótipo deixou de ser apenas visual: o próprio sistema está no ar e funcional em **https://mythos.singularys.net**, com pagamento simulado e VPS reais. As telas novas nasceram como mockups em HTML, revisados antes de virar código, e a apresentação do semestre traz animações das telas reais de implantação, de aplicações e dos tradutores de rede.

# 11. Aplicação

## Fluxo de contratação e provisionamento

No segundo semestre, o fluxo de contratação do Singularys foi ajustado para refletir a experiência real implementada no sistema. A lógica atual prioriza entrada simplificada do usuário, validação progressiva de cadastro e criação da VPS em estado inicial após o pagamento.

#### Fluxo Geral de Compra

1. O visitante acessa a landing page do Singularys;
2. O usuário consulta o catálogo de planos VPS;
3. O usuário seleciona um plano;
4. Caso não esteja autenticado, realiza cadastro ou login;
5. Após criar conta, acessa a dashboard mesmo com cadastro incompleto;
6. O sistema solicita verificação de e-mail por código de seis dígitos;
7. Para contratar, o usuário deve completar o cadastro como PF ou PJ;
8. O plano é adicionado ao carrinho;
9. O usuário prossegue para o checkout;
10. O pagamento é simulado;
11. O sistema registra pedido e pagamento;
12. O sistema cria uma VPS em estado "Aguardando Configuração";
13. A VPS aparece no dashboard do cliente.

#### Fluxo Operacional da VPS

1. O cliente acessa a área "VPS" no menu lateral;
2. O sistema exibe os detalhes da máquina virtual e do plano contratado;
3. Enquanto a VM estiver em estado "Aguardando Configuração", o cliente pode informar:
   - Sistema operacional;
   - Hostname;
   - Usuário SSH;
   - Data center, quando aplicável ao fluxo;
4. O cliente conclui a configuração;
5. O sistema registra a solicitação de provisionamento;
6. Na versão atual, o sistema simula o provisionamento em transação;
7. A VM passa para o estado "Ligada" ou "Ativa";
8. O sistema gera IPv4 simulado e aplica as especificações do plano;
9. O sistema registra evento de sucesso no histórico de provisionamento.

Esse fluxo permitiu validar o comportamento completo da aplicação sem depender de chamadas reais ao ambiente de virtualização, e a estrutura ficou preparada para substituir a simulação por integração efetiva com a API de infraestrutura.

No terceiro semestre, essa substituição aconteceu e o fluxo operacional tornou-se real. O cliente escolhe a distribuição (Debian 13, Debian 13.7 ou Ubuntu 26.04), marca a opção Docker se desejar, dá um nome à máquina e define a senha, que nunca é gravada. Um *worker* clona o template no cluster de virtualização, aplica o cloud-init, liga a máquina, aguarda o primeiro boot terminar e confere a VPS por dentro antes de entregá-la. Se algo falha no meio do caminho, o que foi feito é desfeito e o plano segue valendo. A partir daí, o cliente liga, desliga e reinicia a VPS, abre o terminal, instala aplicações e controla a rede pelo navegador.

## Arquitetura técnica

No segundo semestre, a arquitetura técnica do Singularys foi desenhada para equilibrar simplicidade acadêmica, clareza didática e potencial de evolução. A solução evita complexidade excessiva, mas aplica princípios importantes de organização de software, como separação de responsabilidades, persistência estruturada e modularidade.

#### Stack Tecnológica

| Camada | Tecnologia | Finalidade |
| --- | --- | --- |
| Linguagem | PHP 8 | Implementação do back-end e regras de negócio |
| Arquitetura | MVC | Separação entre controle, domínio, persistência e apresentação |
| Banco de dados | MariaDB/MySQL | Persistência relacional das entidades do sistema |
| Acesso a dados | PDO | Comunicação segura com o banco de dados |
| Front-end | Bootstrap 5 | Interface responsiva |
| Estilos | CSS com Design Tokens | Padronização visual |
| Scripts | JavaScript | Máscaras, interações e comportamentos de tela |
| Infraestrutura planejada | Plataforma de virtualização | Gerenciamento de máquinas virtuais |
| Provisionamento planejado | cloud-init | Configuração inicial automatizada da VPS |

#### Estrutura de Pastas

```text
Portal_MVC/
├─ public/
│  ├─ index.php
│  ├─ css/
│  │  ├─ tokens.css
│  │  ├─ app.css
│  │  └─ style*.css
│  └─ js/
├─ app/
│  ├─ controllers/
│  ├─ dao/
│  ├─ models/
│  ├─ core/
│  ├─ services/
│  └─ views/
│     └─ partials/
├─ config/
│  ├─ config.php
│  ├─ database.php
│  └─ rotas.php
└─ docs/
```

A pasta `public` representa a raiz web da aplicação e concentra o `index.php`, que atua como **front controller**. As requisições passam por esse ponto de entrada e são direcionadas pelo roteador conforme a whitelist definida em `config/rotas.php`.

A pasta `app` concentra o núcleo da aplicação. Os `controllers` coordenam os fluxos; os `dao` realizam acesso ao banco de dados; os `models` representam entidades de domínio; o `core` agrupa recursos estruturais; os `services` concentram integrações; e as `views` armazenam as telas e parciais reutilizáveis.

#### Camadas da Aplicação

O fluxo geral da arquitetura pode ser representado da seguinte forma:

```text
Navegador
   ↓
public/index.php
   ↓
Roteador
   ↓
Controller
   ↓
DAO → Conexao/PDO → MariaDB
   ↓
Model / Helper / Service
   ↓
View
   ↓
Resposta ao usuário
```

Essa estrutura favorece a manutenção do projeto. Quando uma regra de negócio precisa ser alterada, ela tende a ficar concentrada no Controller, Model, DAO ou Service correspondente, sem exigir modificação indiscriminada em todas as telas. Da mesma forma, alterações visuais podem ser feitas nas Views e arquivos CSS sem comprometer a persistência dos dados.

No terceiro semestre, a pilha tecnológica cresceu para atender à operação real. Na tabela, o que foi acrescentado aparece em negrito:

![Tecnologias utilizadas](./assets/tecnologias.png)

| Camada | Tecnologia (em negrito o que é novo) |
| --- | --- |
| Núcleo do sistema | PHP, PDO, **APIs próprias** |
| Serviço do assistente virtual | **Node.js, Express, Mongoose** |
| Portal público e portal logado | HTML, CSS, JavaScript, Bootstrap 5, **design system `od-`** |
| Painel de monitoramento (Iris) | **React com Vite** |
| Dados | MariaDB, **MongoDB**, Redis, **InfluxDB** |
| Virtualização | **Cluster de virtualização, ZFS, cloud-init, Docker** |
| Rede e borda | **Cloudflare, Traefik, NAT64/DNS64, CLAT** |
| Documento | **Dompdf** (contrato em PDF) |

**Núcleo e interfaces.** Por dentro, o núcleo manteve a separação de responsabilidades herdada do MVC: o Controller recebe a requisição, o **Service** concentra a regra de negócio e o DAO persiste. O que mudou foi o papel dele: em vez de montar as telas, ele serve APIs ao portal público, ao portal logado e ao painel da equipe, que são sistemas separados. O trabalho demorado vai para filas no Redis e é executado por *workers*. A escrita no datacenter passa por um **agente** dedicado, separado do portal.

### SPA e frameworks

O portal logado do cliente se comporta como uma aplicação de página única nos pontos em que a pessoa mais age: na tela da VPS, ligar o firewall, abrir uma porta ou instalar uma aplicação atualiza só o pedaço afetado. O JavaScript pede o fragmento de HTML daquela parte e troca no lugar, e o mesmo HTML serve a página inteira e o fragmento. Os frameworks entram onde o problema pede: **Express e Mongoose** no serviço do assistente (API de conversas e modelo de dados), e **React com Vite** no **Iris**, o painel de monitoramento da equipe, uma SPA em tela cheia.

**Arquitetura distribuída e tolerância a falhas.** Em setembro a produção saiu de um servidor único para **servidores separados por papel**, acompanhando a separação entre o núcleo e as interfaces. Os servidores rodam num cluster de três nodes: se um node cai, o cluster sobe os serviços dele nos outros, e quando ele volta os serviços são rebalanceados.

![Arquitetura distribuída](./assets/arquitetura_distribuida.png)

Quatro mecanismos seguram o sistema quando algo dá errado: **fila confiável** (o que falha volta à fila, o que não sai vai para a dead-letter e gera alerta), **saga com compensação** (a implantação que falha é desfeita), **reconciliador** (confere periodicamente banco, MongoDB e datacenter) e **alarme no celular** da equipe.

## Funcionalidades implementadas

A implementação foi organizada em sprints, permitindo evolução progressiva e validação parcial das funcionalidades.

#### Sprint 1: Cadastro, Portal e Identidade Visual

A primeira sprint concentrou-se na criação da base funcional do sistema. Foram implementados o cadastro inicial por e-mail e senha, o login, a verificação de e-mail por código de seis dígitos, a complementação cadastral como pessoa física ou jurídica, o gerenciamento de telefones e endereços, o catálogo de planos, o carrinho, o checkout com pagamento simulado e o painel administrativo.

Também foi realizada uma evolução significativa da interface visual. A área logada passou a utilizar layout com barra lateral, componentes padronizados, formulários organizados em seções, ícones, máscaras de entrada para CPF, CNPJ, CEP e telefone, além de design tokens para centralizar a identidade da marca.

#### Sprint 2: Máquinas Virtuais VPS

A segunda sprint concentrou-se no domínio operacional. Foi implementado o dashboard de VPS, com exibição de máquinas virtuais contratadas e seus respectivos estados. A interface apresenta cartões com detalhes da máquina virtual e detalhes do plano contratado.

Enquanto a VM está em estado "Aguardando Configuração", o usuário pode escolher o sistema operacional, definir hostname e usuário SSH. Ao concluir a configuração, o sistema simula o provisionamento, altera o estado da máquina, gera um IPv4 público simulado, aplica as especificações do plano e registra evento de sucesso.

Também foram definidos catálogos de data centers e distribuições Linux, incluindo Debian, Ubuntu Server, AlmaLinux e Rocky Linux.

#### Funcionalidades Planejadas

Entre as funcionalidades planejadas para evolução estão a integração real com a API de virtualização, o provisionamento automatizado por cloud-init, a integração com gateway de pagamento real, melhorias no painel administrativo, criação de rotinas de renovação de faturas, snapshots, backups e a assistente de IA Ava.

A Ava foi planejada como assistente de atendimento e apoio ao usuário, integrada por proxy PHP a um servidor próprio de IA, sem exposição direta do endpoint ao navegador.

No terceiro semestre, a maior parte dessas funcionalidades planejadas foi entregue, e outras surgiram com a operação real. A tabela registra as entregas na ordem em que aconteceram:

| Quando | Funcionalidade |
| --- | --- |
| Junho | VM real ligada à conta; **terminal no navegador**; métricas reais; **energia real**; **provisionamento real** com cloud-init e destruição real |
| Junho e julho | **Marketplace de aplicações Docker** de um clique; firewall visual por VPS |
| Julho e agosto | VPS nascendo só com IPv6; segundo fator de autenticação; **wiki pública**; **troca de plano, períodos e renovação** |
| Agosto e setembro | Saga de operações; **núcleo com APIs** e separação do portal público, do portal logado e do painel da equipe; servidores por papel; agente do datacenter |
| Setembro | **Catálogo no MongoDB** com revisões imutáveis; **Gateway 64 e CLAT** ligados no painel |
| Outubro | Painel de saúde da operação, com notificações e consertos; novo design das telas do cliente |
| Outubro e novembro | **Assistente virtual** na landpage e no painel (a "Ava" planejada); fábrica de templates das distribuições |
| Novembro | **Contrato em PDF**; **aggregation** no reconciliador |

Continuam planejadas a cobrança real por gateway de pagamento, a criação de snapshots e backups pelo próprio cliente e a validação das personas com entrevistas.

### Contrato em PDF

O contrato fica na aba **Contrato** de "Sua conta". A biblioteca **Dompdf** transforma um template HTML A4 em PDF, com configuração restritiva e fontes embutidas. O aceite dos termos é gravado no cadastro, na mesma transação que ativa a conta, com o hash SHA-256 do texto aceito. Só o titular baixa o contrato da própria conta, com proteção CSRF, limite de downloads e registro na auditoria. Enquanto a cobrança é simulada, toda folha leva a faixa "DOCUMENTO SIMULADO, SEM VALOR JURÍDICO".

### Rede IPv6 first

As VPS nascem só com **IPv6 público**. Para alcançar o que só existe em IPv4, o cliente liga dois tradutores no painel, com um clique cada: o **Gateway 64** (NAT64 com DNS64), para destinos chamados por nome, e o **CLAT** (*Customer-side transLATor*), para o IPv4 escrito à mão.

![Rede IPv6](./assets/rede_ipv6.png)

## Segurança e governança

Desde o segundo semestre, o Singularys incorpora práticas de segurança compatíveis com o escopo acadêmico e com a natureza do sistema. Entre as medidas adotadas estão o uso de hash seguro para senhas, controle de acesso baseado em papéis, sessões de usuário, whitelist de rotas, PDO com *prepared statements* e escape de saída em telas.

A política de integridade do banco evita dependência de exclusões em cascata. Em vez disso, o projeto utiliza *soft delete* ou revogação lógica para preservar histórico e rastreabilidade. Essa decisão é especialmente importante em sistemas que envolvem contas, contratos, pagamentos e recursos operacionais, pois a exclusão física indiscriminada poderia prejudicar auditoria e consistência.

No domínio operacional, a documentação de engenharia destaca que credenciais sensíveis de VM, como senhas e chaves, não devem ser persistidas de forma insegura. O dashboard principal também evita expor IPv4 e usuário SSH em resumos públicos, reduzindo exposição desnecessária de informações técnicas.

As futuras integrações com o ambiente de virtualização deverão utilizar tokens de API com menor privilégio possível, escopo restrito e registro de eventos. O provisionamento real deverá ocorrer somente após verificação de e-mail, cadastro completo e confirmação de pagamento.

No terceiro semestre, essas diretrizes foram cumpridas e ampliadas. Em agosto de 2026, o projeto adotou a **ISO/IEC 27017** como base estrutural de segurança e passou por auditorias com planos de correção. Entraram o segundo fator de autenticação, obrigatório para a equipe; a confirmação por segundo fator em ações sensíveis; a sessão com tempo máximo, invalidada quando a senha muda; CSRF em todo formulário; *rate limit* em todo fluxo que envia e-mail ou confere segredo; firewall por VPS fechado por padrão, com isolamento entre clientes e trilha de auditoria com ator, alvo e IP. Vale ainda a regra de que o cliente nunca vê o nome de uma tecnologia interna, nem no código que o navegador baixa.

## Evolução da implementação

Durante o segundo semestre, o projeto passou por uma evolução relevante. A proposta inicial estava fortemente centrada no provisionamento automático imediato de máquinas virtuais após pagamento. Com o avanço da análise, percebeu-se que, para uma entrega acadêmica consistente, seria mais adequado construir primeiro a base completa do sistema: identidade, cadastro, contas, planos, pedidos, pagamentos, painel administrativo e estado operacional da VPS.

Essa decisão não representa abandono do objetivo original. Pelo contrário, representa maturidade de engenharia. Um provisionamento automático confiável depende de uma base comercial e administrativa bem definida. Antes de criar máquinas virtuais reais, é necessário saber quem é o cliente, qual conta realizou a contratação, qual plano foi contratado, se o pagamento foi confirmado, qual sistema operacional foi escolhido e quais parâmetros devem ser enviados à infraestrutura.

Assim, a versão do segundo semestre entregou uma fundação sólida e coerente. O provisionamento simulado permitiu validar o fluxo de ponta a ponta e preparar a transição para a integração real com a virtualização, e o projeto evoluiu de uma ideia de automação isolada para uma plataforma completa de contratação e gestão de VPS.

No terceiro semestre, essa aposta se confirmou. Com a base comercial e administrativa pronta, a simulação foi substituída pela integração real sem que o fluxo precisasse ser reescrito. A partir daí, o trabalho passou do sistema que funciona para o sistema que opera e se recupera sozinho, com filas confiáveis, sagas com compensação, reconciliação periódica, alarme para a equipe e um cluster tolerante a falhas.

## Convenções do projeto

O projeto adota convenções para facilitar leitura, manutenção e continuidade por outros desenvolvedores.

- Identificadores de código, nomes de arquivos e SQL devem evitar acentos;
- Textos exibidos ao usuário devem utilizar português brasileiro corretamente acentuado;
- Classes PHP devem seguir PascalCase;
- Arquivos de classe utilizam a extensão `.class.php`;
- Controllers devem concentrar coordenação de fluxo, não consultas SQL extensas;
- DAOs devem concentrar acesso ao banco de dados;
- Models devem representar entidades de domínio;
- Services devem concentrar integrações e rotinas externas;
- Schemas de banco devem ser versionados;
- Seeds de teste devem acompanhar a versão do schema;
- A identidade visual deve ser preferencialmente alterada por meio dos tokens centrais.

No terceiro semestre, somaram-se três convenções: termos técnicos não são traduzidos (*worker*, *rate limit*, *fail-closed*); o comentário de código explica o que o trecho faz, sem registrar histórico; e cada entrega fecha com as réguas de verificação e a documentação atualizada no mesmo commit.

# 12. Síntese do terceiro semestre

O terceiro semestre começou com uma plataforma funcional, mas que ainda simulava a parte mais difícil do produto. O cadastro, a contratação e o painel administrativo estavam prontos; a VPS entregue ao cliente, porém, era apenas um registro no banco, com IPv4 fictício e provisionamento encenado em uma transação. O desafio do semestre era transformar essa simulação em operação real sem desfazer a base construída.

A primeira etapa, em junho, foi ligar o portal à infraestrutura. A VPS passou a ser clonada de um template no cluster de virtualização e configurada por cloud-init, as ações de energia passaram a agir sobre a máquina real e o cliente ganhou um terminal no navegador. Com o servidor funcionando, o trabalho seguiu para o que o cliente faz com ele: o catálogo de aplicações Docker de um clique, o firewall visual e, entre julho e setembro, a rede IPv6, com os tradutores Gateway 64 e CLAT ligados pelo painel.

À medida que a operação crescia, cresceu também a exigência de confiabilidade e de segurança. Em agosto, a ISO/IEC 27017 foi adotada como base de segurança, o sistema passou por auditorias e as operações sobre a VPS passaram a ser conduzidas como sagas, com compensação quando uma etapa falha. Em setembro, o catálogo de aplicações migrou para o MongoDB, com revisões imutáveis, e a arquitetura MVC, que já não atendia a tantos consumidores, deu lugar a um núcleo que serve APIs, separado do portal público, do portal logado e do painel da equipe. A produção deixou o servidor único e foi distribuída em servidores por papel.

A partir de outubro, o foco voltou-se para quem usa o sistema. O design system ganhou uma escala tipográfica fixa e uma gramática própria para as telas do cliente, e a Interação Humano-Computador passou a orientar a interface, com mapas de empatia, personas, diagramas MoLIC e as heurísticas de Nielsen. No mesmo período chegaram o assistente virtual com Inteligência Artificial, o painel de saúde da operação, a fábrica de templates e, em novembro, o contrato em PDF e a aggregation no MongoDB.

Os maiores desafios do semestre foram resolvidos com engenharia e arquitetura de software, sobretudo no back-end. O primeiro foi entregar um servidor totalmente funcional numa rede apenas IPv6 que ainda precisa conversar com a internet IPv4 legada: a tradução combina um gateway NAT64 com DNS64, para destinos chamados por nome, e um tradutor CLAT dentro da própria VPS, para endereços IPv4 escritos diretamente pelos programas, ambos ligados pelo cliente com um clique. O segundo foi fazer uma aplicação Docker subir já com um endereço público funcional: o proxy de borda é reconfigurado a partir do banco de dados, o endereço exibe uma página institucional até a aplicação responder e passa a apontar para ela assim que responde. O terceiro foi tornar a operação confiável: cada operação sobre a VPS segue uma saga com compensação, o trabalho demorado corre em filas com *workers* paralelos e exclusão mútua por VPS, e um reconciliador confere periodicamente se o banco ainda descreve a infraestrutura real. Por fim, o assistente virtual opera com *guardrails* efetivos: responde apenas com base na documentação pública, nunca executa comandos, recusa pedidos de ataque e não expõe detalhes internos da infraestrutura.

O semestre termina com a plataforma em operação em https://mythos.singularys.net: o cliente contrata, implanta e opera a VPS sozinho, e a infraestrutura detecta e corrige boa parte das próprias falhas. O pagamento continua simulado.

Os próximos ciclos seguem o percurso previsto pelo curso. No quarto semestre, front-end e back-end passam a ser desenvolvidos separadamente, com framework SPA, Tailwind CSS e controle de acesso por token e middleware; a entrega torna-se contínua, com Docker, GitHub Actions e Kubernetes local; e a experiência do usuário ganha a validação das personas, a jornada do usuário e uma auditoria de UX. No quinto semestre, o Singularys passa a ter um aplicativo móvel que consome a API da plataforma, no padrão MVVM e com banco local SQLite. No sexto, a plataforma integra web, desktop, dispositivos móveis e sensores IoT, com mineração de dados em tempo real, Inteligência Artificial, qualidade e testes de software e a migração de parte do datacenter local para uma arquitetura de alta disponibilidade em nuvem.

# 13. Referências

AMAZON WEB SERVICES. **NAT64 e DNS64**. Disponível em: https://docs.aws.amazon.com/pt\_br/vpc/latest/userguide/nat-gateway-nat64-dns64.html. Acesso em: 05 nov. 2026.

BARBOSA, Simone Diniz Junqueira; SILVA, Bruno Santana da. **Interação Humano-Computador**. Rio de Janeiro: Elsevier, 2010.

CLOUD-INIT. **Cloud-init Documentation**. Disponível em: https://cloudinit.readthedocs.io/. Acesso em: 02 jun. 2026.

COOPER, Alan. **The Inmates Are Running the Asylum**. Indianapolis: Sams, 1999.

FATEC JAHU. **Manual do Projeto Interdisciplinar**: CST em Desenvolvimento de Software Multiplataforma. Jaú: Fatec Jahu, Centro Paula Souza, dez. 2025.

INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. **ISO/IEC 27017:2015**: Information technology: Security techniques: Code of practice for information security controls based on ISO/IEC 27002 for cloud services. Genebra: ISO, 2015.

MONGODB. **Aggregation Operations**. Disponível em: https://www.mongodb.com/docs/manual/aggregation/. Acesso em: 25 nov. 2026.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY. **The NIST Definition of Cloud Computing**. NIST Special Publication 800-145. Gaithersburg: NIST, 2011. Disponível em: https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-145.pdf. Acesso em: 07 set. 2025.

NIELSEN, Jakob. **10 Usability Heuristics for User Interface Design**. Nielsen Norman Group, 1994, atualizado em 2024. Disponível em: https://www.nngroup.com/articles/ten-usability-heuristics/. Acesso em: 22 nov. 2026.

NORMAN, Donald A. **Design emocional**. Rio de Janeiro: Rocco, 2008.

OSTERWALDER, Alexander; PIGNEUR, Yves. **Business Model Generation**. Hoboken: John Wiley & Sons, 2010.

PRESSMAN, Roger S.; MAXIM, Bruce R. **Engenharia de Software: uma abordagem profissional**. Porto Alegre: AMGH.

RIOS, Larissa Soares de Queiroz. **Intenção de compra no social commerce: um estudo sobre a perspectiva dos consumidores brasileiros**. 2019. Dissertação (Mestrado em Administração) – Universidade Federal de Sergipe, São Cristóvão, 2019. Disponível em: https://ri.ufs.br/bitstream/riufs/14120/2/LARISSA\_SOARES\_QUEIROZ\_RIOS.pdf. Acesso em: 07 set. 2025.

SOMMERVILLE, Ian. **Engenharia de Software**. São Paulo: Pearson.
