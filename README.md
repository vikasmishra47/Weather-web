# Weather Web App

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Fetch%20API-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
[![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B)](https://openweathermap.org/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A responsive weather forecast web application built with **HTML, CSS, and Vanilla JavaScript**, integrating the **OpenWeatherMap API** to display real-time weather conditions, humidity, wind speed, dynamic SVG weather icons, and multi-day 12:00 UTC forecasts.

---

## Application & API Flow

```mermaid
flowchart LR
    U["City Input<br/>(Click or Enter)"] --> FETCH1["GET /data/2.5/weather<br/>(OpenWeatherMap)"]
    FETCH1 -->|"cod != 200"| NF["Show Not Found State"]
    FETCH1 -->|"cod == 200"| CURR["Render Temp, Humidity,<br/>Wind & Weather SVG"]
    CURR --> FETCH2["GET /data/2.5/forecast<br/>(OpenWeatherMap)"]
    FETCH2 --> FC["Filter Upcoming 12:00:00<br/>Render Forecast Cards"]
```

---

## Features

- City search via button click or `Enter` key
- Current temperature (`°C`), weather condition label, humidity (`%`), and wind speed (`m/s`)
- Dynamic weather SVG icons mapped by OpenWeatherMap condition IDs (`clear`, `clouds`, `rain`, `drizzle`, `thunderstorm`, `snow`, `atmosphere`)
- Multi-day forecast cards for upcoming days at `12:00:00`
- Empty search prompt and graceful "City Not Found" error view

---

## Project Structure

```text
Weather-web/
├── assets/
│   ├── bg.jpg
│   ├── message/     # Search prompt & 404 illustrations
│   └── weather/     # SVG condition icons
├── index.html       # App layout & UI states
├── script.js        # OpenWeatherMap fetch calls & DOM updates
├── style.css        # Glassmorphic card styling & responsive layout
├── LICENSE
└── README.md
```

---

## How to Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/vikasmishra47/Weather-web.git
   cd Weather-web
   ```

2. **Configure your API key**
   In `script.js`, set `apiKey` to your own [OpenWeatherMap](https://openweathermap.org/api) API key (for public deployments, proxy requests through a backend so your key isn't exposed in client-side code).

3. **Open `index.html`** in your browser or run a local static server:
   ```bash
   python -m http.server 8000
   ```

---

## License

This project is licensed under the [MIT License](LICENSE).
