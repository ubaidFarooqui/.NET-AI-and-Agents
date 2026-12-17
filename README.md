.NET AI & Agents 🚀

Building Practical AI Applications with C#, .NET, Microsoft.Extensions.AI, and Modern AI Technologies.

Welcome to .NET AI & Agents — a hands-on repository dedicated to exploring and building AI-powered applications using the .NET ecosystem.

This repository contains practical implementations, experiments, and learning projects covering AI chatbots, LLM integrations, tool calling, Retrieval-Augmented Generation (RAG), Model Context Protocol (MCP), local AI models, and AI-powered Web APIs.

The goal is to understand how modern AI technologies can be integrated into real-world applications using C# and .NET.

📚 Repository Contents
#	Section	Description
01	AI Chatbots	Building conversational AI applications and chatbot experiences.
02	Microsoft.Extensions.AI	Exploring Microsoft's unified abstractions for integrating AI services into .NET applications.
03	Tools	Exploring AI tool calling and extending AI capabilities with external functionality.
04	Web Chatbot	Developing web-based AI chatbot applications.
05	RAG Applications	Exploring Retrieval-Augmented Generation to build AI applications grounded in external knowledge.
06	MCP Integration	Exploring Model Context Protocol (MCP) and its integration with AI applications.
07	Local AI Models	Experimenting with locally hosted AI models and local inference.
08	AI Web API	Building AI-powered Web API applications using .NET.
🛠️ Technologies & Tools

The repository focuses on exploring technologies across the .NET AI ecosystem:

C# – Primary programming language.
.NET – Application development framework.
Microsoft.Extensions.AI – Abstractions for working with AI services.
Large Language Models (LLMs) – Integrating language models into applications.
AI Tool Calling – Enabling AI models to interact with external tools and functions.
RAG (Retrieval-Augmented Generation) – Connecting AI models with external knowledge sources.
MCP (Model Context Protocol) – Connecting AI applications with external tools and context.
Local AI Models – Exploring locally running language models.
ASP.NET Core Web APIs – Developing AI-powered backend services.
🎯 Learning Objectives

Through this repository, I aim to:

Understand how to integrate AI capabilities into .NET applications.
Build conversational AI applications using C#.
Explore Microsoft.Extensions.AI and its abstractions.
Implement AI tool calling and function execution.
Understand and experiment with Retrieval-Augmented Generation (RAG).
Explore MCP and AI agent integrations.
Run and experiment with locally hosted AI models.
Develop AI-powered backend services and Web APIs.
Apply AI concepts through practical, hands-on projects.
🚀 Getting Started
Prerequisites

Before exploring the projects, make sure you have:

.NET SDK
Visual Studio or Visual Studio Code
Basic knowledge of C# and .NET
Git installed on your machine

Some projects may require additional dependencies, AI provider credentials, or locally running AI models.

Clone the Repository
bash
git clone https://github.com/ubaidFarooqui/.NET-AI-and-Agents.git


Navigate into the repository:

bash
cd .NET-AI-and-Agents


Explore the individual folders and open the relevant project in your preferred IDE.

Run a Project

Navigate to the project directory containing its .csproj file:

bash
cd 01-AI-Chatbots


Restore dependencies:

bash
dotnet restore


Run the application:

bash
dotnet run


Note: Commands and configuration requirements may vary between projects. Refer to individual project instructions where available.

🔐 Configuration & API Keys

Some projects may require API keys or provider-specific configuration.

For security:

Never commit API keys, passwords, or secrets.
Store sensitive configuration using .NET User Secrets or environment variables.
Keep .env and other sensitive configuration files out of version control.
📂 Project Structure
text
.NET-AI-and-Agents/
│
├── 01-AI-Chatbots/
│
├── 02-Microsoft.Extensions.AI/
│
├── 03-Tools/
│
├── 04-Web-Chatbot/
│
├── 05-RAG-Applications/
│
├── 06-MCP-Integration/
│
├── 07-Local-AI-Models/
│
├── 08-AI-Web API/
│
└── README.md

