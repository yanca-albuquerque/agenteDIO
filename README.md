# AgenteDIO: Automação com Trello e Gemini

Este projeto da aula do DIO consiste em um **Agente de IA** desenvolvido para gerenciar o fluxo de tarefas no Trello através de linguagem natural. O agente utiliza o modelo **Gemini 2.5 Flash** para interpretar comandos do usuário e interagir com as APIs do Trello.

---

## 🚀 Funcionalidades

* **Interação Natural:** Perguntas dinâmicas sobre as tarefas do dia.
* **Gestão de Cards:** Adição automática de tarefas com nome, descrição e data de entrega.
* **Filtros Inteligentes:** Listagem de tarefas por status (A Fazer, Em Andamento, Concluído).
* **Movimentação de Status:** Atualização de progresso das tarefas via chat.
* **Contexto Temporal:** Identificação automática da data atual para organização.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.14.4**
* **Google ADK (Agent Development Kit):** Orquestração do agente de IA.
* **Trello API (via trello-python-client):** Integração com o quadro de tarefas.
* **Python-dotenv:** Gerenciamento de variáveis de ambiente.

---

📈 Exemplo de Uso:

Ao iniciar o agente, ele perguntará:

"Olá! No dia 07/05/2026, quais são as suas tarefas?"

Resposta do usuário: "Preciso terminar a automação e editar os livros."

O agente processará as informações e criará automaticamente os cards no board AgenteDIO na lista A FAZER.
