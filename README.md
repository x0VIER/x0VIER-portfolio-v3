<div align="center">

# 🚀 x0VIER Portfolio v3

![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.3-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Modern IT Professional Portfolio | System Administration | Cloud Engineering | Cybersecurity**

[🌐 Live Demo](https://vierport-quwcnn.development.space) · [📝 Full Chat History](./CHAT_HISTORY.md) · [🐛 Report Bug](https://github.com/x0VIER/x0VIER-portfolio-v3/issues) · [✨ Request Feature](https://github.com/x0VIER/x0VIER-portfolio-v3/issues)

</div>

---

## 📖 About This Project

This is a **production-ready portfolio website** built for IT professionals, system administrators, and cloud engineers. It showcases technical expertise through interactive features, live data integration, and AI-powered content generation.

**Built with modern web technologies and 100% free tools.**

### 🎯 Perfect For
- IT Professionals seeking employment
- System Administrators showcasing skills
- Cloud Engineers building personal brand
- DevOps Engineers demonstrating expertise
- Anyone in cybersecurity or infrastructure

---

## ✨ Features

### 🎨 Interactive UI
- ⚡ **Animated Particle Background** - Smooth purple particles using @tsparticles
- ⌨️ **Terminal Typing Animations** - Dynamic text effects with job title rotation
- 🎯 **Clickable Skill Boxes** - Interactive modals showing related GitHub projects with progress bars
- 📊 **Animated Progress Bars** - Visual skill proficiency (PowerShell 90%, Python 88%, etc.)
- 🌊 **Smooth Scroll Animations** - Elements fade in as you scroll

### 📊 Live Data Integration
- 📈 **GitHub Stats Dashboard** - Real-time repo count (97+), followers, and project data
- 💰 **Cryptocurrency Tracker** - Live prices for 8 major cryptos (BTC, ETH, SOL, ADA, LINK, DOT, AVAX, POL)
- 🔒 **Cybersecurity News Feed** - Latest 5 security threats and vulnerabilities from The Hacker News
- 📰 **IT Trends Dashboard** - Current trends in AI/ML, Cloud Computing, and Zero Trust Security

### 🤖 AI-Powered Blog
- ✍️ **Automated Blog Generation** - Creates articles in security researcher style (emulates Brian Krebs/Troy Hunt)
- 🔗 **Custom Input Support** - Generate posts from URLs or custom topics
- 🖼️ **Accurate Image Generation** - AI-generated images matching article content with JSON prompts
- 📝 **Professional Writing** - Direct, factual, technical tone with specific details

### 📱 Multi-Page Application
- 🏠 **Home** - Hero, skills, projects, experience
- 📊 **Dashboard** - Crypto tracker, security news, IT trends
- 📝 **Blog** - AI-generated articles and cybersecurity insights
- 📄 **Resume** - Professional resume page with PDF download

### 🎯 Additional Features
- 📱 **Mobile Responsive** - Works seamlessly on all devices
- ⚡ **Fast Loading** - Optimized with Vite for sub-second load times
- 🔍 **SEO Friendly** - Proper meta tags and semantic HTML
- 🔄 **Auto-Updating** - GitHub projects sync automatically via API
- 💜 **Professional Design** - Clean purple terminal aesthetic

---

## 🛠 Tech Stack

<table>
<tr>
<td valign="top" width="50%">

### Frontend
- **React 18.3** - UI library
- **Vite 6.3** - Build tool
- **TailwindCSS 3.4** - Styling
- **React Router 7.1** - Routing

### Libraries
- **@tsparticles/react** - Particles
- **react-type-animation** - Typing
- **react-intersection-observer** - Scroll
- **recharts** - Charts
- **lucide-react** - Icons
- **react-markdown** - Markdown

</td>
<td valign="top" width="50%">

### APIs (All Free!)
- **GitHub API** - Repos & stats
- **CoinGecko API** - Crypto prices
- **The Hacker News RSS** - Security news
- **OpenAI API** - Blog generation (optional)

### Deployment
- **Development** (current)
- **Vercel** (recommended)
- **Netlify** (alternative)
- **GitHub Pages** (free option)

</td>
</tr>
</table>

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ ([Download](https://nodejs.org/))
- pnpm ([Install](https://pnpm.io/installation))
- Git ([Download](https://git-scm.com/))

### Installation

```bash
# Clone the repository
git clone https://github.com/x0VIER/x0VIER-portfolio-v3.git
cd x0VIER-portfolio-v3

# Install dependencies
pnpm install

# Start development server
pnpm dev

# Open in browser
# http://localhost:5173
```

### Build for Production

```bash
# Build optimized bundle
pnpm run build

# Preview production build
pnpm preview
```

---

## 📁 Project Structure

```
x0VIER-portfolio-v3/
├── src/
│   ├── App.jsx                    # Main app with routing
│   ├── App.css                    # Global styles
│   ├── index.css                  # Base CSS
│   ├── main.jsx                   # Entry point
│   ├── assets/
│   │   └── avatar.png             # Custom logo
│   └── components/
│       ├── AutoBlogWriter.jsx     # AI blog generator
│       ├── CryptoTracker.jsx      # Crypto prices
│       ├── CyberNews.jsx          # Security news
│       ├── Dashboard.jsx          # Dashboard page
│       └── LiveCyberNews.jsx      # Live news feed
├── public/
│   └── V_Vier_Ultimate_Resume.pdf # Resume PDF
├── docs/
│   ├── COMPLETE_DOCUMENTATION.md  # Technical docs
│   ├── DEVELOPMENT_INSTRUCTIONS.md # Development guide
│   └── screenshots/               # Screenshots
├── CHAT_HISTORY.md                # Full development history
├── CONTRIBUTING.md                # Contribution guide
├── LICENSE                        # MIT License
└── README.md                      # This file
```

---

## ⚙️ Configuration

### Update Personal Info

Edit `src/App.jsx`:

```javascript
// Line ~20: Update email
const email = "your-email@example.com"

// Line ~25: Update GitHub username
const githubUsername = "your-username"

// Line ~55: Update skills
const skills = [
  { name: 'Your Skill', icon: IconName, keywords: ['keyword'], level: 90 },
  // ...
]
```

### Change Color Theme

```bash
# Replace purple (#a78bfa) with your color
cd src
sed -i 's/#a78bfa/#YOUR_COLOR/g' App.jsx
sed -i 's/#a78bfa/#YOUR_COLOR/g' components/*.jsx
```

### Update Avatar

Replace `src/assets/avatar.png` (recommended: 512x512px PNG)

### Update Resume

Replace `public/V_Vier_Ultimate_Resume.pdf`

---

## 🌐 Deployment

### Deploy to Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

Or connect your GitHub repo to Vercel for automatic deployments.

### Deploy to Netlify

```bash
# Install Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod --dir=dist
```

### Deploy to GitHub Pages

```json
// Add to package.json
"homepage": "https://your-username.github.io/x0VIER-portfolio-v3",
"scripts": {
  "predeploy": "pnpm run build",
  "deploy": "gh-pages -d dist"
}
```

```bash
pnpm add -D gh-pages
pnpm run deploy
```

**See [docs/DEPLOYMENT_INDEPENDENCE_GUIDE.md](./docs/DEPLOYMENT_INDEPENDENCE_GUIDE.md) for detailed instructions.**

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [CHAT_HISTORY.md](./CHAT_HISTORY.md) | **Complete development history** - Read this first! |
| [docs/COMPLETE_DOCUMENTATION.md](./docs/COMPLETE_DOCUMENTATION.md) | Full technical documentation (50+ pages) |
| [docs/DEVELOPMENT_INSTRUCTIONS.md](./docs/DEVELOPMENT_INSTRUCTIONS.md) | Development instructions (400+ lines) |
| [docs/DEPLOYMENT_INDEPENDENCE_GUIDE.md](./docs/DEPLOYMENT_INDEPENDENCE_GUIDE.md) | Deployment and hosting guide |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | How to contribute |

---

## 🤖 For Development Team Agents

**To help the user with this portfolio:**

1. Read [CHAT_HISTORY.md](./CHAT_HISTORY.md) for full context
2. Read [docs/DEVELOPMENT_INSTRUCTIONS.md](./docs/DEVELOPMENT_INSTRUCTIONS.md) for detailed instructions
3. Clone the repo and start helping!

```bash
cd /home/ubuntu
gh repo clone x0VIER/x0VIER-portfolio-v3
cd x0VIER-portfolio-v3
pnpm install
pnpm dev
```

**Key preferences**:
- Purple theme (#a78bfa)
- Terminal aesthetic
- No AI-sounding language
- Security researcher writing style
- Contact: loc9oel@icloud.com

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

---

## 📝 License

This project is licensed under the **MIT License** - see [LICENSE](./LICENSE) for details.

---

## 📞 Contact

**V Vier (x0VIER)**

- 📧 Email: loc9oel@icloud.com
- 🐙 GitHub: [@x0VIER](https://github.com/x0VIER)
- 🌐 Portfolio: [vierport-quwcnn.development.space](https://vierport-quwcnn.development.space)

---

## 🙏 Acknowledgments

- **Design Inspiration**: Brian Krebs, Troy Hunt
- **Particle Effects**: @tsparticles
- **Icons**: Lucide React
- **APIs**: GitHub, CoinGecko, The Hacker News
- **Built with**: Development Team

---

## 🎯 Project Goals

This portfolio demonstrates:

✅ Modern web development (React, Vite, TailwindCSS)  
✅ API integration (GitHub, CoinGecko, RSS)  
✅ Real-time data (crypto prices, GitHub stats)  
✅ AI integration (automated blog generation)  
✅ Professional design (clean, responsive, accessible)  
✅ Best practices (documentation, version control, deployment)  

---

<div align="center">

### ⭐ Star this repo if you find it helpful!

**Made with 💜 by [x0VIER](https://github.com/x0VIER)**

**Built with 🤖 by [Development Team](https://development.im)**

</div>
