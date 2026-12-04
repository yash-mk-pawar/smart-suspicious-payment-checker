# 🛡️ Smart Suspicious Payment Checker

An end-to-end **Financial Crime & Anti-Money Laundering (AML) Alert Triage Assistant** built with **Python, NLP, Machine Learning (Scikit-learn), ChromaDB, and Local LLMs (Ollama)**.

Banks and payment platforms flag thousands of unusual transactions every day, yet most alerts turn out to be legitimate customer habits. This project combines **statistical risk scoring** with a **Retrieval-Augmented Generation (RAG) pipeline** to evaluate payment behavior, look up relevant AML compliance rules, check for normal customer lookalikes, and write plain-language review summaries.

---

## ✨ Key Features

- 🧹 **NLP Payment Note Cleaning:** Extracts red-flag keywords, word counts, round-amount indicators, and near-threshold flags from raw payment descriptions.
- 📊 **Machine Learning Risk Scoring:** Combines numerical transaction behavior with TF-IDF text features in a Scikit-learn `RandomForestClassifier` pipeline to produce a `0–100` risk score.
- 📚 **Local RAG Knowledge Base:** Splits AML compliance rules and legitimate lookalike guidelines into overlapping chunks, embeds them locally via Ollama (`nomic-embed-text`), and stores them in **ChromaDB**.
- 🤖 **Grounded LLM Investigation Notes:** Uses Ollama (`llama3.2`) to synthesize transaction facts, ML risk scores, and retrieved AML rules into structured, human-readable review notes without hallucinating external facts.
- 🔒 **100% Local & Privacy-First:** Runs completely locally using Ollama and ChromaDB—no external API keys or cloud data exposure required.

---

## 🗂️ Project Architecture

```text
smart-suspicious-payment-checker/
├── data/
│   ├── transactions.csv               # Synthetic bank transactions & payment notes
│   ├── transactions_engineered.csv    # Cleaned NLP & behavioral features
│   ├── scored_test_transactions.csv   # Held-out test transactions with ML risk scores
│   └── aml_rules.txt                  # AML compliance rules & normal lookalike guidelines
├── notebooks/
│   ├── 01_data_and_nlp_features.ipynb # Step 1: Generate data & extract NLP/behavioral features
│   ├── 02_ml_risk_model.ipynb         # Step 2: Train Random Forest risk model & save evaluation chart
│   ├── 03_rag_rules_indexer.ipynb     # Step 3: Chunk AML rules, embed with Ollama & index in ChromaDB
│   └── 04_rag_llm_checker.ipynb       # Step 4: Retrieve rules, score risk & generate LLM review notes
├── chroma_db/                         # Persistent ChromaDB vector store (auto-created)
├── outputs/
│   ├── ml_risk_evaluation.png         # Confusion matrix & top feature importances
│   ├── risk_model.pkl                 # Serialized Scikit-learn pipeline (via pickle)
│   └── sample_payment_reviews.txt     # Generated suspicious vs. normal case review reports
├── .gitignore
├── PROJECT_EXPLAINER.txt
└── requirements.txt

```

---

## 🛠️ Tech Stack

* **Language:** Python 3.14
* **Data & NLP:** NumPy, Pandas, Regular Expressions (`re`), TF-IDF Vectorization
* **Machine Learning:** Scikit-learn (`ColumnTransformer`, `Pipeline`, `RandomForestClassifier`), `pickle`
* **Visualization:** Matplotlib, Seaborn
* **RAG & Local LLMs:** Ollama (`nomic-embed-text`, `llama3.2`), ChromaDB

---

## 🚀 How to Run Locally

### 1. Clone the Repository & Install Python Packages

```bash
git clone [https://github.com/yash-mk-pawar/smart-suspicious-payment-checker.git](https://github.com/yash-mk-pawar/smart-suspicious-payment-checker.git)
cd smart-suspicious-payment-checker
pip install -r requirements.txt

```

### 2. Pull Required Ollama Models

Make sure [Ollama](https://ollama.com/) is installed and running locally on `http://localhost:11434`, then pull the embedding and chat models:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2

```

### 3. Run the Modular Notebooks in Order

Open the `notebooks/` folder in VS Code or Jupyter Notebook and run each notebook sequentially:

1. `notebooks/01_data_and_nlp_features.ipynb` — Creates synthetic normal and suspicious transactions and engineers NLP features.
2. `notebooks/02_ml_risk_model.ipynb` — Trains the Random Forest risk scorer, saves `outputs/ml_risk_evaluation.png`, and exports `outputs/risk_model.pkl`.
3. `notebooks/03_rag_rules_indexer.ipynb` — Creates `data/aml_rules.txt`, chunks the rules with overlap, and indexes embeddings in `chroma_db/`.
4. `notebooks/04_rag_llm_checker.ipynb` — Evaluates sample suspicious and normal payments and saves plain-language review briefs to `outputs/sample_payment_reviews.txt`.

---

## 📈 Sample Evaluation & Output

* **Model Evaluation:** `outputs/ml_risk_evaluation.png` displays the test set confusion matrix and top numerical + TF-IDF risk drivers.
* **Review Summary Format:** Each checked transaction produces a four-part analyst brief:
1. **Risk Summary**
2. **Matching Rules**
3. **Could This Be Normal Activity?**
4. **Suggested Next Step**



---

## 👤 Author

**Yash Manoj Pawar**

GitHub: [@yash-mk-pawar](https://www.google.com/search?q=https://github.com/yash-mk-pawar)

