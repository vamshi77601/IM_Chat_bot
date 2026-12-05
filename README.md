🤖 IM_Chatbot
An intelligent Incident TriageManagement AI chatbot designed to provide real-time interactive responses using Large Language Models (LLMs). The chatbot supports natural language conversations, contextual understanding, and can be deployed using Docker for seamless portability and scalability.

🚀 Project Overview
IM_Chatbot is a ncident TriageManagement AI application that enables users to interact with an AI-powered assistant through a user-friendly interface. The application leverages modern NLP technologies to deliver accurate and context-aware responses.

Key Features
💬 Real-time chatbot interaction
🧠 Context-aware conversation handling
⚡ Fast response generation
🐳 Docker containerization support
🔄 Easy deployment and scalability
📱 Responsive user interface
🔒 Secure and isolated deployment environment
🏗️ Architecture
+--------------------+
|    User Interface  |
+---------+----------+
          |
          v
+--------------------+
|  IM_Chatbot Server |
+---------+----------+
          |
          v
+--------------------+
|   LLM Integration  |
|   (Phi-3/Ollama)   |
+--------------------+
🛠️ Technologies Used
Python
Docker
Ollama
Phi-3 Model
REST API
ChromaDB
Git & GitHub
📂 Project Structure
IM_Chatbot/
│
├── app/
│   ├── chatbot.py
│   ├── api.py
│   └── utils.py
│
├── templates/
│
├── static/
│
├── Dockerfile
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
⚙️ Installation
Clone the Repository
git clone https://github.com/<your-github-username>/IM_Chatbot.git

cd IM_Chatbot
Install Dependencies
pip install -r requirements.txt
🐳 Running with Docker
Pull Image from Docker Hub
docker pull <dockerhub-username>/ollama-custom:latest
Run Container
docker run -d -p 11434:11434 --name ollama <dockerhub-username>/ollama-custom:latest
Start Phi-3 Model
docker exec -it ollama ollama run phi3
▶️ Running the Application
python app.py
Access the application at:

http://localhost:5000
📸 Screenshots
Chat Interface
Add screenshots here

screenshots/chat-ui.png
Response Generation
Add screenshots here

screenshots/chat-response.png
🧪 Testing
Run tests using:

pytest
📈 Future Enhancements
Voice-enabled chatbot
Multi-language support
User authentication
Conversation history storage
Fine-tuned custom AI models
Cloud deployment (Azure/AWS)
