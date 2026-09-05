# PAISAkroTRADE 📈

A virtual stock trading Android application built with Java. The app allows users to search stocks, view stock details, simulate buying and selling, manage a portfolio, save favorites, view stock charts, and read related financial news.

## ✨ Features

* 🔍 Stock search with autocomplete
* 📊 View stock prices and market information
* 💰 Virtual buying and selling of stocks
* 📁 Portfolio management
* ⭐ Add stocks to favorites
* 📈 View SMA stock charts
* 📰 Read stock-related financial news
* 📤 Share news articles
* 💾 Local storage for portfolio and favorites
* 💵 Starts with $20,000 virtual cash

## 🛠️ Tech Stack

### Android

* Java
* Android SDK
* AndroidX
* Material Components
* RecyclerView
* Volley
* Gson
* Picasso
* OkHttp

### APIs & Backend

* Node.js
* REST APIs
* Tiingo API for stock market data
* News API for financial news
* Highcharts for stock charts

## 📱 Screenshots

### Home Page

<p float="left">
  <img src="./other/home-page1.png" width="20%" />
  <img src="./other/home-page2.png" width="20%" />
  <img src="./other/home-page3.png" width="20%" />
  <img src="./other/home-page4.png" width="20%" />
</p>

### Stock Details

<p float="left">
  <img src="./other/details-page1.png" width="20%" />
  <img src="./other/details-page2.png" width="20%" />
  <img src="./other/details-page3.png" width="20%" />
  <img src="./other/details-page4.png" width="20%" />
</p>

## 🎥 Demo

![App Demo](./other/demo.gif)

## ⚙️ Getting Started

### Requirements

* Android Studio
* JDK 8 or higher
* Android SDK
* Gradle

### Installation

1. Clone the repository:

```bash
git clone https://github.com/vaid75/PAISAkroTRADE.git
```

2. Open the project in Android Studio.

3. Sync the project with Gradle.

4. Configure the required backend/API endpoints.

5. Build and run the application on an Android emulator or physical device.

## 🔌 Backend Configuration

The application uses a backend to retrieve stock market data and financial news.

The backend requires:

* **Tiingo API** for stock data
* **News API** for financial news

API keys should be stored securely using environment variables and should **never be committed to the repository**.

Example:

```javascript
const TIINGO_API_KEY = process.env.TIINGO_API_KEY;
const NEWS_API_KEY = process.env.NEWS_API_KEY;
```

If you are running the backend locally, update the API endpoint configuration in the Android application to point to your local backend.

## 📂 Project Structure

```text
PAISAkroTRADE/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           ├── res/
│           └── AndroidManifest.xml
│
├── other/
│   ├── demo.gif
│   ├── home-page1.png
│   ├── home-page2.png
│   ├── home-page3.png
│   ├── home-page4.png
│   ├── details-page1.png
│   ├── details-page2.png
│   ├── details-page3.png
│   └── details-page4.png
│
└── README.md
```

## 🧩 Main Components

| Component                | Purpose                                      |
| ------------------------ | -------------------------------------------- |
| `MainActivity.java`      | Home screen, search, portfolio and favorites |
| `DetailsActivity.java`   | Stock details, trading and news              |
| `ApiCall.java`           | Handles API requests                         |
| `Company.java`           | Stock/company data model                     |
| `News.java`              | News data model                              |
| `LocalStorage.java`      | Stores portfolio and favorites locally       |
| `CustomNewsAdapter.java` | Displays financial news                      |
| `CustomGridAdapter.java` | Displays stock information                   |
| `FavoriteSection.java`   | Manages favorite stocks                      |
| `PortfolioSection.java`  | Manages portfolio stocks                     |
| `SplashActivity.java`    | Application splash screen                    |

## ⚠️ Note

The original cloud backend is no longer hosted. Therefore, features that depend on live stock and news data require a working backend and valid API credentials.

## 🚀 Future Improvements

* Migrate network calls to Retrofit
* Add comprehensive unit and UI tests
* Add offline data caching
* Improve API security
* Add dark mode
* Improve accessibility and responsive UI
* Add more technical indicators and portfolio analytics

## 👩‍💻 Developer

**Vaidehi Singh**

GitHub: https://github.com/vaid75

---

## 📄 License

This project is provided for educational and portfolio purposes.
