# JobGenie — Resume Parser & Job Matcher

## Setup

1. Install dependencies:
```
pip install -r requirements.txt
```

2. Add your `company_logos/` folder inside `static/`

3. Run the app:
```
python app.py
```

4. Open http://127.0.0.1:5000

## File Structure
```
jobgenie/
├── app.py
├── jobs.csv
├── requirements.txt
├── templates/
│   ├── index.html
│   └── results.html
└── static/
    ├── logo.png
    ├── secondimage.jpg
    ├── style.css
    ├── chatbot.js
    └── company_logos/   ← add your logos here
```
