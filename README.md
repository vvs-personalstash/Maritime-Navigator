# 🚢 Maritime-Nav

**AI-powered Maritime Route Optimization & Port Management System**  
Built with **React Native**, **Expo**, **Node.js**, **Express**, **MongoDB**, and **Google Maps API**.

---

## 🛠 Problem Statement

Maritime operations often suffer from inefficient route planning, leading to increased fuel consumption, longer travel times, and reduced operational efficiency. Existing tools lack:

- Real-time route visualization and monitoring
- Centralized port and voyage management
- AI-powered optimization for fuel efficiency, time, and safety
- Seamless access across mobile and web platforms

**Maritime-Nav** addresses these challenges by providing an AI-driven, cross-platform application that empowers shipping companies and maritime professionals with intelligent route optimization, interactive maps, and centralized port management.

---

## 🚀 Overview

Maritime-Nav is a full-stack cross-platform application designed to optimize shipping routes, enhance port management, and visualize voyages in real-time. The system empowers maritime operators with AI-driven route suggestions, fuel efficiency insights, and interactive maps — all in one unified platform.

---

## 🌟 Key Features

- 📱 **Cross-Platform Application**  
  Built using React Native with Expo for seamless performance across Android, iOS, and Web platforms.

- 🗺️ **Interactive Route Visualization**  
  Real-time Google Maps integration with custom markers, polylines, and live voyage tracking.

- ⚙️ **AI-Driven Optimization Controls**  
  Dynamic sliders for adjusting route parameters such as safety, fuel efficiency, and time — with real-time feedback.

- 🏢 **Port & Voyage Management**  
  Centralized database to manage port information, voyage history, and route analytics powered by MongoDB.

- � **Analytics Dashboard**  
  Real-time analytics showing fuel savings, efficiency metrics, and voyage statistics.

- �🔒 **Secure & Scalable Backend**  
  Node.js and Express-based REST API for handling requests, user operations, and real-time data.

---

## 🛠️ Tech Stack

### Frontend (Client)
- **React Native** with **Expo Router** for navigation
- **TypeScript** for type safety
- **Expo SDK 53** with various modules:
  - Location services
  - Maps integration
  - Camera access
  - Linear gradients
  - Gesture handling
- **Lucide React Native** for icons
- **React Navigation** for tab-based navigation

### Backend (Server)
- **Node.js** with **Express.js**
- **MongoDB** with **Mongoose** ODM
- **CORS** for cross-origin requests
- **dotenv** for environment configuration

### Database
- **MongoDB** for storing ports, voyages, and analytics data

---

## � Project Structure

```
Maritime-Nav/
├── client/                 # React Native mobile app
│   ├── app/               # Expo Router pages
│   │   ├── (tabs)/        # Tab-based navigation
│   │   │   ├── index.tsx  # Home/Dashboard
│   │   │   ├── map.tsx    # Interactive map
│   │   │   ├── voyages.tsx # Voyage management
│   │   │   ├── analytics.tsx # Analytics dashboard
│   │   │   └── settings.tsx # App settings
│   │   ├── [voyage].tsx   # Dynamic voyage details
│   │   └── _layout.tsx    # Root layout
│   ├── components/        # Reusable UI components
│   │   ├── MapView.tsx    # Map component
│   │   ├── OptimizationForm.tsx # Route optimization form
│   │   └── PortSelector.tsx # Port selection component
│   ├── services/          # API service layer
│   │   └── api.ts         # HTTP client for backend
│   ├── hooks/             # Custom React hooks
│   └── assets/            # Static assets (images, icons)
├── server/                # Node.js backend API
│   ├── index.js          # Main server file with routes
│   ├── seed_ports.js     # Database seeding script
│   └── package.json      # Server dependencies
└── package.json          # Root package.json
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas)
- **Expo CLI** (for mobile development)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Maritime-Nav
   ```

2. **Install root dependencies**
   ```bash
   npm install
   ```

3. **Install server dependencies**
   ```bash
   cd server
   npm install
   ```

4. **Install client dependencies**
   ```bash
   cd ../client
   npm install --legacy-peer-deps
   ```

### Database Setup

1. **Start MongoDB** (if running locally)
   ```bash
   # On macOS with Homebrew
   brew services start mongodb-community
   
   # Or start manually
   mongod
   ```

2. **Seed the database**
   ```bash
   cd server
   node seed_ports.js
   ```

### Running the Application

1. **Start the backend server**
   ```bash
   cd server
   npm run dev
   # Server will run on http://localhost:3001
   ```

2. **Start the frontend client**
   ```bash
   cd client
   npm run dev
   # Follow Expo CLI instructions to run on device/simulator
   ```

### Environment Configuration

Create a `.env` file in the `server` directory:

```env
MONGODB_URI=mongodb://localhost:27017/shiproute
PORT=3001
```

---

## 📱 Features Overview

### 🏠 Dashboard
- Quick overview of key metrics
- Recent voyages summary
- Navigation to main features

### 🗺️ Interactive Map
- Real-time route visualization
- Port markers and information
- Route optimization controls

### 🚢 Voyage Management
- Create and manage voyages
- View voyage history
- Track voyage status and metrics

### 📊 Analytics
- Fuel savings tracking
- Efficiency metrics
- Performance insights
- Cost optimization reports

### ⚙️ Route Optimization
- AI-powered route suggestions
- Parameter adjustment (safety, fuel, time)
- Real-time calculation of distances and estimates

---

## 🔌 API Endpoints

### Ports
- `GET /api/ports` - Fetch all ports
- `POST /api/ports` - Create new port

### Voyages
- `GET /api/voyages` - List all voyages
- `POST /api/voyages` - Create new voyage
- `GET /api/voyages/:id` - Get voyage details

### Route Optimization
- `POST /api/optimize-route` - Calculate optimized route

### Analytics
- `GET /api/analytics` - Get analytics data

---

## 🧪 Development Scripts

### Root Level
```bash
npm install          # Install root dependencies
```

### Server
```bash
npm start           # Start production server
npm run dev         # Start development server with nodemon
```

### Client
```bash
npm run dev         # Start Expo development server
npm run build:web   # Build for web platform
npm run lint        # Run ESLint
```

---

## 📈 Future Enhancements

- 🌤️ **Weather Integration** - Real-time weather data for route planning
- 🔐 **User Authentication** - Multi-user support with role-based access
- 📡 **Real-time Tracking** - Live vessel position tracking
- 🧠 **Advanced AI** - Machine learning for predictive analytics
- 🌍 **Multi-language** - Internationalization support
- 📱 **Push Notifications** - Real-time alerts and updates
- 📊 **Advanced Reporting** - Detailed analytics and export features
- ⚡ **Performance Optimization** - Enhanced loading and caching

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support

For support, email support@maritime-nav.com or create an issue in the GitHub repository.

---

**Built with ❤️ for the maritime industry**


