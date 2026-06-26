# Customer Support Ticket Classifier

A simple Flask web app that classifies customer support tickets into categories using rule-based NLP (keyword matching + stemming). No machine learning model is used.

---

## How It Works

```
User types a support message
        │
        ▼
  Text Preprocessing
  (lowercase → tokenize → remove stopwords → stem with PorterStemmer)
        │
        ▼
  Keyword Matching
  (compare stemmed tokens against keyword dictionary per category)
        │
        ▼
  Score Each Category
  (count keyword hits per class)
        │
        ▼
  Pick Highest Score
        │
        ├── Payment Issue
        ├── Technical Problem
        ├── Product Inquiry
        ├── Refund Request
        ├── Delivery Issue
        └── Unknown (if score = 0)
```

---

## Categories

| Category | Example Keywords |
|---|---|
| Payment Issue | payment, declined, billing, invoice, charge |
| Technical Problem | error, crash, bug, login, not working |
| Product Inquiry | price, specs, availability, size, warranty |
| Refund Request | refund, return, money back, cancel, exchange |
| Delivery Issue | shipping, tracking, lost, delayed, package |

---

## Project Structure

```
Customer-Support-Ticket-Classifier/
├── app.py              # Flask app — routes and NLP classifier logic
├── main.py             # Entry point
├── templates/
│   └── index.html      # Frontend HTML form
├── requirements.txt    # Python dependencies
├── pyproject.toml      # Project config
└── .python-version     # Python version pin
```

---

## API

**GET** `/predict?text=your+message`

**POST** `/predict`
```json
{ "text": "my payment was declined" }
```

**Response**
```json
{ "class": "Payment Issue" }
```

---

## Setup & Run

```bash
# 1. Clone the repo
git clone https://github.com/techakash32/Customer-Support-Ticket-Classifier.git
cd Customer-Support-Ticket-Classifier

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the app
python main.py
```

Then open `http://127.0.0.1:5000` in your browser.

---

## Dependencies

- Python 3.x
- Flask
- NLTK (stopwords, PorterStemmer)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| NLP | NLTK (rule-based) |
| Frontend | HTML (Jinja2 template) |
| Classification | Keyword scoring, no ML model |
