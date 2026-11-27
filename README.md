# 🌦️ Weather App

A modern, responsive weather app built with **React** and **Vite**. The background changes with the weather: a glowing sun for clear days, falling rain, lightning storms, snow, drifting clouds, fog, and a starry night sky.

![Weather App Screenshot](./screenshot.png)

## ✨ Features

- 🔍 City search with autocomplete suggestions and keyboard navigation
- 📍 "Use my location" with the browser Geolocation API
- 🎨 Animated, colour-changing backgrounds for each weather condition
- 🌡️ Current temperature, conditions, and daily high and low
- 📊 Details: feels like, humidity, wind, pressure, UV index, rain chance, sunrise and sunset
- ⏱️ 24-hour forecast and 7-day forecast
- 🔄 °C / °F toggle
- 💾 Remembers your last location, units, and recent searches
- ⚠️ Loading and error states, with a Retry button
- 📱 Fully responsive and accessible (keyboard support, reduced-motion support)

## 🛠️ Tech Stack

- [React 18](https://react.dev/)
- [Vite](https://vitejs.dev/)
- Plain CSS (CSS variables, glassmorphism, keyframe animations)
- [Open-Meteo API](https://open-meteo.com/) for weather and geocoding (no API key required)
- [BigDataCloud](https://www.bigdatacloud.com/) free reverse geocoding for "Use my location"

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/weather-app.git

# Go into the project folder
cd weather-app

# Install dependencies
npm install

# Start the development server
npm run dev
```

Open the URL shown in the terminal (usually `http://localhost:5173`).

### Build for production

```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
weather-app/
├── public/
│   └── weather-icons/
├── src/
│   ├── components/
│   │   ├── SearchBar.jsx
│   │   ├── WeatherCard.jsx
│   │   ├── WeatherDetails.jsx
│   │   ├── Forecast.jsx
│   │   ├── WeatherBackground.jsx
│   │   └── Loading.jsx
│   ├── services/
│   │   └── weatherApi.js
│   ├── utils/
│   │   └── weatherCodes.js
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── index.html
├── package.json
└── README.md
```

## 🧠 How It Works

1. The user searches for a city, and the app looks up its coordinates with the Open-Meteo Geocoding API.
2. The coordinates are sent to the Open-Meteo Forecast API for current, hourly, and daily data.
3. The weather code is mapped to a label, an icon, and a theme (`clear-day`, `rain`, `snow`, and so on) in `weatherCodes.js`.
4. `WeatherBackground.jsx` renders the matching CSS animation, and `App.css` switches the colour gradient.

## 🌐 Deployment

Deploy for free on **Vercel** or **Netlify**:

1. Push the project to GitHub.
2. Import the repository on [Vercel](https://vercel.com/) or [Netlify](https://www.netlify.com/).
3. Use the build command `npm run build` and the output directory `dist`.

## 🔮 Future Improvements

- Temperature chart with Recharts
- Air quality index
- Weather alerts
- Unit tests with Vitest and React Testing Library
- PWA support for offline use

## 🙏 Credits

- Weather data by [Open-Meteo](https://open-meteo.com/)
- Reverse geocoding by [BigDataCloud](https://www.bigdatacloud.com/)

## 👩‍💻 Author

**Yamini Arulmurugan**

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [Yamini Arulmurugan](https://www.linkedin.com/in/yamini-arulmurugan-56434232a)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
