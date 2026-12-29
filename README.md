# PDF-Based RAG System using LangChain, Sentence Transformers and ChromaDB

## 📌 Project Overview

This project implements a basic Retrieval-Augmented Generation (RAG) pipeline that loads PDF documents, splits their content into smaller chunks, converts the text into numerical embeddings, and stores them in a ChromaDB vector database.

It also performs semantic similarity search to retrieve the most relevant document chunks based on a user's query.

The main goal is to make information retrieval from PDF documents easier and more efficient.

## 🚀 Features

- **PDF Loading:** Automatically loads multiple PDF files using PyPDFLoader.
- **Text Chunking:** Splits large documents into smaller chunks using RecursiveCharacterTextSplitter.
- **Embedding Generation:** Uses Sentence Transformers to convert text into numerical embeddings.
- **Vector Database:** Stores document chunks and embeddings in ChromaDB.
- **Semantic Search:** Finds relevant document chunks based on the meaning of a query.
- **Top-K Retrieval:** Retrieves the top 5 most relevant document chunks.

## 🛠️ Technologies Used

- Python
- LangChain
- PyPDFLoader
- RecursiveCharacterTextSplitter
- Sentence Transformers
- all-MiniLM-L6-v2
- ChromaDB
- Scikit-learn
- NumPy

## 🔄 RAG Pipeline Workflow

The project follows these steps:

1. **Document Loading:** Load PDF documents and extract their text.
2. **Text Splitting:** Divide extracted text into smaller chunks.
3. **Embedding Generation:** Convert text chunks into vector embeddings using Sentence Transformers.
4. **Vector Storage:** Store embeddings, text and metadata in ChromaDB.
5. **Query Processing:** Convert the user's question into an embedding.
6. **Similarity Search:** Compare the query embedding with stored document embeddings.
7. **Document Retrieval:** Retrieve the top 5 relevant document chunks.

## 🧠 Embedding Model

This project uses:

**all-MiniLM-L6-v2**

- Embedding dimensions: 384
- Converts text into numerical vectors.
- Helps identify semantically similar content.

## 📊 Project Output

Example results from the project:

total pdfs: 2
total pages: 32

embedding dimensions= 384

embeddings shape: (321, 384)

total documents added in vector store= 321

retrieved 5 documents


## 🎯 Learning Outcomes

Through this project, I learned:

- How to build a document ingestion pipeline.
- How to work with LangChain document loaders.
- How to split large documents into smaller chunks.
- How text embeddings work.
- How to create and use a persistent ChromaDB vector database.
- How semantic similarity search helps retrieve relevant information.

## 🔮 Future Improvements

- Integrate an LLM for generating answers using retrieved context.
- Build an interactive chatbot for PDF question answering.
- Add support for more document formats.
- Improve retrieval accuracy and document ranking.

## 👨‍💻 Author

**Tanmaya Kumar Panda**

- GitHub: https://github.com/tanmaya2112
- LinkedIn: https://www.linkedin.com/in/tanmaya-kumar-panda-662a41325

---

⭐ If you find this project interesting, feel free to explore the repository!