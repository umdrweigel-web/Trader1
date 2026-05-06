TraderProfile AI – Render Starterpaket

Projektstruktur:

traderprofile-ai-render/
├── server.js
├── package.json
└── public/
    └── index.html

Render Einstellungen:

1. Render.com öffnen
2. New → Web Service
3. GitHub Repository verbinden
4. Build Command:
   npm install

5. Start Command:
   npm start

6. Environment Variable:
   OPENAI_API_KEY = dein OpenAI API Key

7. Deploy klicken

Danach:
Deine Webseite läuft unter der Render-Adresse.
Das HTML ruft /api/analyze auf.
Der Server ruft OpenAI sicher mit deinem API-Key auf.
