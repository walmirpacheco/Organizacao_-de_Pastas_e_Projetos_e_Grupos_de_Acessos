# Organização de Pastas e Projetos e Grupos de Acessos

## Tecnologias Utilizadas

Este projeto foi desenvolvido utilizando as seguintes ferramentas e plataformas:

| Tecnologia | Finalidade |
|------------|------------|
| **GCP (Google Cloud Platform)** | Infraestrutura em nuvem, hospedagem de recursos e serviços |
| **Admin Google** | Gerenciamento de usuários, grupos e permissões organizacionais |
| **Terraform** | Infraestrutura como Código (IaC) para provisionamento e versionamento dos recursos |
| **VSCode** | Ambiente de desenvolvimento integrado (IDE) para edição e versionamento dos códigos |

---

## Visão Geral

Este documento descreve a estrutura da minha organização no GitHub, dividida em duas partes principais:
1. **Organização de pastas e projetos** (primeira imagem)
2. **Grupos de acessos** (segunda imagem)

Toda a estrutura é gerenciada via **Terraform** e aplicada na **GCP**, com os grupos de usuários sincronizados pelo **Admin Google**.

---

## Primeira Imagem – Organização de Pastas e Projetos

A imagem abaixo representa a hierarquia da organização `walmirfp-install-org`, seus departamentos e os respectivos repositórios (projetos).

![Organização de Pastas e Projetos](./images/1_Organizacao.jpg)

### Explicação da imagem

Conforme ilustrado na **primeira imagem** acima, a organização está estruturada da seguinte forma:

| Departamento | Repositório / Projeto |
|--------------|------------------------|
| **Devops** | `dev-devops-iac` |
| **Comercial** | `dev-comercial-mobile-prod` |
| **Mobile** | `dev-comercial-mobile-prod` e `dev-desenvolvimento-mobile-dev` |
| **Produção** | `dev-comercial-mobile-prod` |
| **Desenvolvimento** | `dev-desenvolvimento-mobile-dev` |
| **ERP** | `dev-erp-dev` → `dev-erp-prod` (via ambiente de Produção) |

**Fluxo de trabalho identificado na imagem:**
- O repositório `dev-comercial-mobile-prod` é compartilhado pelos times Comercial, Mobile e Produção.
- O repositório `dev-desenvolvimento-mobile-dev` é compartilhado pelos times Desenvolvimento e Mobile.
- O ERP possui um fluxo separado: `dev-erp-dev` (desenvolvimento) e `dev-erp-prod` (produção).

**Como o Terraform atua aqui:**
- Cada repositório/projeto é provisionado como um módulo Terraform.
- As pastas (departamentos) são organizadas como workspaces ou diretórios dentro do repositório de IaC.

---

## Segunda Imagem – Grupos de Acessos

A imagem abaixo define os grupos de acesso da organização, ou seja, quais times têm permissões sobre os projetos.

![Grupos de Acessos](./images/2_Organizacao_Grupos.jpg)

### Explicação da imagem

Conforme ilustrado na **segunda imagem** acima, os seguintes grupos de acesso existem na organização:

| Grupo | Responsabilidade |
|-------|------------------|
| `walmirpacheco.com` | Site institucional e presença digital |
| `marketing` | Estratégias de marketing, conteúdo e campanhas |
| `devops` | Automação, CI/CD e infraestrutura |
| `sre` | Confiabilidade, monitoramento e performance |
| `financeiro` | Gestão financeira, contratos e orçamentos |

**Integração com Admin Google:**
- Estes grupos são sincronizados diretamente com o **Google Admin**.
- A associação de usuários aos grupos é gerenciada via Google Workspace.
- O **Terraform** consome esses grupos via provider do Google para atribuir permissões nos projetos da GCP.

---

## Relação entre as duas imagens

A **primeira imagem** (pastas e projetos) mostra **o que** existe na organização.  
A **segunda imagem** (grupos de acesso) mostra **quem** tem acesso aos projetos.

| Grupo (2ª imagem) | Projetos relacionados (1ª imagem) |
|-------------------|------------------------------------|
| `devops` | `dev-devops-iac` |
| `sre` | `dev-comercial-mobile-prod`, `dev-erp-prod` |
| `marketing` / `walmirpacheco.com` | Podem ter acesso a repositórios front-end ou institucionais |
| `financeiro` | Acesso restrito (possivelmente apenas a documentos ou ERPs) |

---
