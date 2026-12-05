# Homingo-Edition-01
# 💊 MediSaathi AI — Elder-Friendly Medicine & Prescription Reader

**Live Web App:** [https://vipins-homingo-edition1.netlify.app](https://vipins-homingo-edition1.netlify.app)  
**Hackathon:** Homingo Hackathon · Edition 01 (LLM Apps Track)  
**Author:** Vipin

---

## 🎯 The Real-World Problem
In Indian households, elderly parents and family members frequently struggle to read small text on tablet blister strips or handwritten prescriptions. Common confusion leads to dangerous mistakes—such as taking painkillers on an empty stomach, taking acidity capsules after meals instead of before breakfast, or accidentally combining two brands that share the exact same active salt (e.g., *Combiflam* + *Brufen*).

## 💡 The Solution
**MediSaathi AI** is an accessible, zero-friction web assistant that translates medicine names and prescriptions into simple, elder-friendly **English** and **Hindi (हिंदी)** guidance—complete with **voice readout (`🔊 Listen`)**, **voice input (`🎤 Speak`)**, **`A+ Big Text` mode**, and automatic **active-salt clash warnings**.

---

## ✨ Key Features
- **3 Flexible Input Modes:**
  1. **Single Medicine Search with Live Autocomplete:** Instant suggestions across common Indian brands and generic salts.
  2. **Voice Input (`🎤 Speak`):** Built-in Web Speech API support so elders can speak a medicine name aloud instead of typing.
  3. **Full Prescription / Multi-Strip Mode:** Paste multiple tablets at once to verify meal rules and check for overlapping active salts.
- **3-Layer Hybrid Knowledge Architecture (Zero-Crash Reliability):**
  1. **Layer 1 — Gemini 2.5 Flash Structured Clinical Decoding:** When a user provides a Gemini API key, the model returns strict JSON detailing generic salt, therapeutic effect, meal timing, side effects, and precautions.
  2. **Layer 2 — Grounded Indian Pharmacy Database:** Instant offline lookup for everyday Indian medications (*Dolo 650, Pan 40, Augmentin 625, Azithral 500, Telma 40, Ecosprin 75, Atorva 10, Metformin, Montair LC, Zerodol-SP, Shelcal 500, Thyronorm*, etc.).
  3. **Layer 3 — Live Public Medical APIs:** Queries the U.S. National Library of Medicine (**NLM RxNorm API**) and **Wikipedia REST Medical Summary API** to retrieve verified profiles for global drug names even without an API key.
- **Drug-to-Drug Clash Guardrail:** Automatically flags duplicate NSAID / Paracetamol combinations (e.g., *Combiflam + Brufen* or *Zerodol-SP + Dolo 650*).
- **Accessibility First:** One-click **English / हिंदी** toggle, **`A+ Big Text`** mode, and browser **Text-to-Speech (`en-IN` / `hi-IN`)**.

---

## 🛠️ Tech Stack & Public APIs Used
- **Frontend:** HTML5, CSS3 (Responsive Grid, Keyframe Animations), Vanilla JavaScript (ES6+)
- **LLM Integration:** Google Gemini API (`gemini-2.5-flash` with JSON schema enforcement)
- **Public Medical & Browser APIs:**
  - [NLM RxNorm REST API](https://rxnav.nlm.nih.gov/) (Drug name normalization & verification)
  - [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/) (Pharmacological summaries)
  - Web Speech API (`SpeechRecognition` & `speechSynthesis` for voice input/output)
- **Hosting:** Netlify Static Deployment ([vipins-homingo-edition1.netlify.app](https://vipins-homingo-edition1.netlify.app))

---

## 🚀 Local Setup & Running Instructions

No build tools, Node modules, or backend servers are required.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/medisaathi-ai.git
   cd medisaathi-ai