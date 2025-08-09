# BoozeBin

![React](https://img.shields.io/badge/-React-blue?logo=react&logoColor=white)

## 📝 Description

BoozeBin is a web application built with React, designed to help you discover and explore a wide variety of beverages. While the specific functionality is not provided, the inclusion of 'testing' in the features suggests a robust and reliable user experience. Built using React, BoozeBin prioritizes a responsive and interactive front-end for seamless browsing. Further details about the specific use case of this application are not available, but the foundational elements indicate a project focused on delivering a user-friendly web experience for beverage enthusiasts.

## ✨ Features

- 🧪 Testing
- 🕸️ Web


## 🛠️ Tech Stack

- ⚛️ React


## 📦 Key Dependencies

```
@google/generative-ai: ^0.24.0
@heroui/react: ^2.7.4
@supabase/supabase-js: ^2.49.1
dotenv: ^16.5.0
framer-motion: ^12.4.10
js-cookie: ^3.0.5
lucide-react: ^0.487.0
react: ^19.0.0
react-dom: ^19.0.0
react-icons: ^5.5.0
supabase: ^2.20.12
```

## 🚀 Run Commands

- **dev**: `npm run dev`
- **build**: `npm run build`
- **start**: `npm run start`
- **lint**: `npm run lint`
- **test**: `npm run test`


## 📁 Project Structure

```
.
├── boozebin
│   ├── eslint.config.mjs
│   ├── jest.config.js
│   ├── jsconfig.json
│   ├── next.config.mjs
│   ├── package.json
│   ├── postcss.config.mjs
│   ├── public
│   │   ├── Cocktails_PlaceHolder.jpg
│   │   ├── LogoNoBackground.png
│   │   ├── LogoWithText.png
│   │   ├── background.jpg
│   │   ├── backgroundBooze.jpg
│   │   ├── boozebinLogo.png
│   │   ├── boozebinLogoTransparent.png
│   │   ├── demoImages
│   │   │   ├── Fruits.jpg
│   │   │   ├── Juices.webp
│   │   │   ├── Tupac.webp
│   │   │   ├── sampler.png
│   │   │   ├── sampler2.png
│   │   │   ├── sampler3.jpg
│   │   │   ├── sampler4.jpg
│   │   │   └── titos.jpg
│   │   ├── file.svg
│   │   ├── globe.svg
│   │   ├── next.svg
│   │   ├── vercel.svg
│   │   ├── window.svg
│   │   └── wineSymbol.png
│   ├── src
│   │   ├── DrinkRecommendationService.js
│   │   ├── ImageIngredientDetectionService.js
│   │   ├── app
│   │   │   ├── favicon.ico
│   │   │   ├── globals.css
│   │   │   ├── header.js
│   │   │   ├── image-detection
│   │   │   │   └── page.js
│   │   │   ├── layout.js
│   │   │   ├── login
│   │   │   │   └── page.js
│   │   │   ├── page.js
│   │   │   ├── providers.js
│   │   │   ├── register
│   │   │   │   └── page.js
│   │   │   └── saved-drinks
│   │   │       └── page.js
│   │   ├── components
│   │   │   ├── ui
│   │   │   │   ├── AlertNotification.jsx
│   │   │   │   ├── DetectedIngredientsList.jsx
│   │   │   │   ├── DrinkComponent.jsx
│   │   │   │   ├── FormInput.jsx
│   │   │   │   ├── ImageUploader.jsx
│   │   │   │   ├── IngredientDetectionCanvas.jsx
│   │   │   │   ├── IngredientsTable.jsx
│   │   │   │   ├── LogoHeader.jsx
│   │   │   │   ├── NavigationDropdown.jsx
│   │   │   │   ├── PurpleButton.jsx
│   │   │   │   ├── Remember.jsx
│   │   │   │   ├── SavedDrinkList.jsx
│   │   │   │   ├── ScrollShadow.jsx
│   │   │   │   └── card.jsx
│   │   │   └── useIngredients.js
│   │   ├── model
│   │   │   ├── DrinkRecomendation.js
│   │   │   └── Ingredient.js
│   │   └── supabaseClient.js
│   ├── tailwind.config.js
│   └── tests
│       ├── FormInput.test.jsx
│       ├── IngredientTable.test.jsx
│       ├── __mocks__
│       │   └── supabaseClient.js
│       └── jest.setup.js
└── doc
    └── classDiagramIntermediate.png
```

## 🛠️ Development Setup

### Node.js/JavaScript Setup
1. Install Node.js (v18+ recommended)
2. Install dependencies: `npm install` or `yarn install`
3. Start development server: (Check scripts in `package.json`, e.g., `npm run dev`)

---
