# Automação: Criação de Repositório em Organização via GitHub API

Este guia detalha o processo técnico para criar um repositório dentro de uma organização do GitHub utilizando a API REST. Este processo pode ser facilmente convertido em um script Shell, Python ou uma Skill para agentes de IA.

## 1. Requisitos Prévios

*   **Personal Access Token (PAT):** O token deve ter o escopo `repo` (para criar o repositório e realizar o push inicial) e `admin:org` (se necessário gerenciar permissões da organização).
*   **Nome da Organização:** O nome exato da organização (slug) onde o repositório será criado.
*   **Nome do Repositório:** O nome desejado para o novo projeto.

---

## 2. Passo a Passo Técnico

### Passo A: Criação Remota via API
Utilizamos um `POST` para o endpoint de repositórios da organização.

**Comando (cURL):**
```bash
curl -X POST \
  -H "Authorization: token SEU_TOKEN_AQUI" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/orgs/NOME_DA_ORGANIZACAO/repos \
  -d '{
    "name": "nome-do-repositorio",
    "private": false,
    "auto_init": true,
    "description": "Criado via Automação"
  }'
```
*   `auto_init: true`: Cria automaticamente o README.md e a branch `main`, facilitando o clone imediato.
*   `private`: Defina como `true` ou `false` conforme a necessidade.

### Passo B: Clone e Autenticação
Para manipular o conteúdo logo após a criação, clonamos o repositório embutindo o token na URL para evitar prompts de senha em ambientes automatizados.

```bash
git clone https://USUARIO:TOKEN@github.com/NOME_DA_ORGANIZACAO/NOME_DO_REPO.git
```

### Passo C: Primeiro Deploy (Opcional)
Navegue até a pasta, adicione os arquivos necessários e faça o push.

```bash
cd nome-do-repositorio
echo "# Documentação Inicial" > README.md
git add .
git commit -m "initial commit"
git push origin main
```

---

## 3. Script de Automação Rápida (Shell)

Você pode salvar o conteúdo abaixo como `create_repo.sh` para uso recorrente:

```bash
#!/bin/bash
ORG="xavantys-corp"
REPO_NAME=$1
TOKEN="SEU_TOKEN_AQUI"

if [ -z "$REPO_NAME" ]; then
  echo "Uso: ./create_repo.sh nome-do-repo"
  exit 1
fi

# 1. Criar na API
curl -X POST -H "Authorization: token $TOKEN" \
  -d "{\"name\":\"$REPO_NAME\", \"auto_init\":true}" \
  https://api.github.com/orgs/$ORG/repos

# 2. Clonar
git clone https://xavanty:$TOKEN@github.com/$ORG/$REPO_NAME.git
```

## 4. Dicas de Segurança
*   **Nunca** deixe o token fixo no código (hardcoded) em repositórios públicos.
*   Use Variáveis de Ambiente (`export GITHUB_TOKEN=...`).
*   Em GitHub Actions, use `${{ secrets.GITHUB_TOKEN }}`.
