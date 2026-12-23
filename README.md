# Momentum AI: Live Agent Demo

An interactive prototype of the **Momentum AI** voice agent console. It shows how our AI agents answer calls in Hindi, English and Hinglish, book appointments, send WhatsApp confirmations and update the CRM, all in real time.

Built by **Momentum AI**, an AI startup incubated at DTU Innovation & Incubation Foundation, Delhi Technological University.

- Website: [momentumaisolutions.in](https://momentumaisolutions.in)
- Email: momentumai18@gmail.com
- Instagram: [@momentumai__](https://www.instagram.com/momentumai__)

![Live call](docs/live-call.png)

## What the demo shows

### 1. Live demo
Pick one of four sample agents and watch a call happen:

| Agent | Business | What it does |
|---|---|---|
| AI Receptionist | Smile Care Dental Clinic, Rohini | Books appointments, answers fees, timings and doctor questions |
| Lead Qualifier | Skyline Realty, Gurugram | Qualifies BHK and budget, books site visits |
| Booking Line | Spice Route Café, Hauz Khas | Table reservations, menu and timing questions |
| Admissions Desk | Bright Future Academy, Laxmi Nagar | Course enquiries, fees, free demo class booking |

- **Play sample call:** a full scripted call with voice.
- **Call the agent live:** the phone rings, the agent picks up and the call is fully hands-free. Speak after the agent, it replies out loud and starts listening again on its own.
  - Live captions show your words while you speak.
  - Tap the mic while the agent is talking to interrupt it, or tap it while it listens to mute.
  - If you stay quiet, the agent checks in ("Hello? Kya aap line par hain?").
  - Understands spoken times and numbers like "saade 4 baje", "char baje", "four people at eight pm".
  - You can also type as the caller at any time.
- The agent reacts to what the caller actually says: greetings, "who are you?", thanks and goodbyes, pain or urgency, reschedules, and extra questions like payment, parking, Jain food, scholarships or RERA. When it doesn't understand, it says so in a new way and guides the caller back instead of repeating itself.
- The agent replies in the caller's language, answers questions from the knowledge base, lets callers change a slot mid-call and hands over to staff when asked.
- The side panel shows every action as it happens: booking, WhatsApp confirmation, CRM update, reminder and the updated schedule.

![Live call listening](docs/live-listening.png)

### 2. Dashboard
Calls handled, bookings, after-hours calls, response time, calls by hour, caller language split, outcomes and a recent calls table. Calls made in the demo appear at the top.

![Dashboard](docs/dashboard.png)

### 3. Agent setup
Edit the business details (timings, fees, address and more), click **Test in live demo**, and the agent answers with the new details right away. Toggles for voice, Google Calendar, WhatsApp Business, CRM and human hand-off.

![Agent setup](docs/agent-setup.png)

## Try these lines in a live call

- `kal shaam 6 baje ka appointment milega?`
- `saade 4 baje chalega`
- `fees kitni hai?`
- `nahi, 7 baje karo`
- `staff se baat karni hai`
- `I want to book a table for 4 tomorrow at 8 pm`

## Run it

It is a single static page with no build step and no backend.

- **Locally:** open `index.html` in a browser, or run `python3 -m http.server` in this folder and open `http://localhost:8000`.
- **Netlify:** drag this folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect this repo with no build command and publish directory `/`.
- **GitHub Pages:** Settings, Pages, deploy from the `main` branch, root folder.

The live voice call needs HTTPS (Netlify or GitHub Pages), Chrome or Edge, an internet connection and microphone permission. Typing works everywhere.

## Notes

- This is a **front-end prototype** for demos. Conversations run on a built-in rule engine, so it works offline and stays reliable during a pitch. Real client agents run on a live voice AI stack.
- Business names, call logs and dashboard numbers are **sample data**.

## Project structure

```
index.html        The full demo (HTML, CSS and JavaScript in one file)
assets/           Momentum AI logo marks
docs/             Screenshots for this README
```

## Team

- **Vansh Malik**, Founder & CEO
- **Keshav Raj**, Co-Founder
- **Sagar Yadav**, Co-Founder & CMO
- **Krish Kumar**, Tech Lead

Built by [Vansh Malik](https://vanshportfoliodtu.netlify.app).

© 2026 Momentum AI. All rights reserved.
