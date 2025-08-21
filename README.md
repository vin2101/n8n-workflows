# 🟢 n8n Workflows – Aprendizado de Vinicius Moraes

[![n8n](https://img.shields.io/badge/n8n-Workflow-blue?style=for-the-badge&logo=n8n)](https://n8n.io/)  
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)  

Olá! 👋 Eu sou **Vinicius Moraes**, estudante de **Sistemas de Informação na Unisanta**. Este repositório contém meus **workflows em JSON do n8n**, criados durante meu aprendizado da ferramenta.

---

## 🎯 Objetivo do Repositório

- Documentar meu **processo de aprendizado** no n8n.  
- Compartilhar **workflows práticos** que podem servir de referência para outros desenvolvedores e entusiastas.  
- Experimentar **automação de tarefas e integrações entre serviços**.  

---

## 📂 Estrutura do Repositório

/workflows
├── workflow-exemplo1.json
├── workflow-exemplo2.json
└── ...

- **/workflows**: contém os arquivos JSON exportados do n8n.  
- Cada arquivo pode ser **importado diretamente** no n8n para testar os fluxos.  

---

## ⚡ Como Usar

1. Faça o download do arquivo JSON desejado.  
2. Abra o n8n na sua máquina ou na versão cloud.  
3. Clique em **Import** e selecione o arquivo JSON.  
4. Explore o workflow, teste e adapte conforme suas necessidades.

> 💡 **Dica:** Verifique todas as credenciais e endpoints antes de executar os workflows, especialmente se envolver APIs externas.

---

## 📌 Exemplo de Workflow

```json
{
  "name": "Exemplo de Notificação",
  "nodes": [
    {
      "parameters": {
        "text": "Olá, este é um teste do workflow!"
      },
      "name": "Enviar Notificação",
      "type": "n8n-nodes-base.notify",
      "typeVersion": 1,
      "position": [450, 300]
    }
  ],
  "connections": {}
}
