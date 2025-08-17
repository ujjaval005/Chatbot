# Full-Stack Chatbot with Local History

This is a modern, responsive chatbot application featuring a sleek front-end interface and a powerful Python back-end. It allows users to have conversations with an AI model and saves the chat history locally in the browser.

---

### ✨ Features

- **Modern & Responsive UI:** A clean, dark-themed interface that looks great on both desktop and mobile devices.
- **Real-time Conversation:** Engage in interactive conversations with an AI model.
- **Recent Chat History:** Your conversations are saved in the browser's local storage, allowing you to revisit them later.
- **Typing Indicator:** A "bot is typing" animation provides a more interactive user experience.
- **Modular Back-End:** The Python Flask server is decoupled from the front-end, making it easy to manage and update.

---

### 🚀 How to Run

This project consists of a separate front-end and back-end. You will need to run both simultaneously.

#### **1. Back-End (Python + Flask)**

The back-end server handles the API requests and communicates with the AI model.

**Prerequisites:**
- Python 3.x
- An OpenRouter API Key

**Setup:**
1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd <your-repository-folder>
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Set up environment variables:**
    - Create a file named `.env` in the root directory.
    - Add your OpenRouter API key to this file:
      ```
      OPENROUTER_API_KEY="your_api_key_here"
      ```
4.  **Run the server:**
    ```bash
    python app.py
    ```
    The back-end server will now be running, typically on `http://127.0.0.1:5000`.

#### **2. Front-End (HTML, CSS, JS)**

The front-end is a single `index.html` file that can be opened directly in a browser.

**Setup:**
1.  **Open `index.html`:** Simply open the `index.html` file in your preferred web browser.
2.  **Connect to the Back-End:**
    - **Important:** Before you can chat, you must tell the front-end where your back-end is running.
    - Open the `index.html` file in a code editor.
    - Find the `sendMessage` function and update the `backendUrl` variable with the URL of your running server (e.g., `http://127.0.0.1:5000/chat`).

---

### 🛠️ Tech Stack

- **Front-End:**
  - HTML5
  - Tailwind CSS
  - Vanilla JavaScript
- **Back-End:**
  - Python
  - Flask
- **AI Integration:**
  - OpenRouter API

---

### ⚙️ Configuration

- **API Key:** This project requires an API key from [OpenRouter.ai](https://openrouter.ai/) to function. Make sure to add your key to the `.env` file as described in the setup instructions.
- **CORS:** If you deploy the front-end and back-end to different domains, you may need to configure Cross-Origin Resource Sharing (CORS) on the Flask server to allow requests from your front-end's domain.
