# ChemLab Quest - Interactive Chemistry Education Game

## 🧪 Project Overview

ChemLab Quest is an interactive chemistry education game that makes learning chemical elements and compounds fun and engaging. Players can discover elements, perform chemical reactions, unlock achievements, and progress through different levels as they master the fundamentals of chemistry.

## ✨ Features

### 🎮 Game Mechanics
- **Element Discovery**: Explore and learn about chemical elements and compounds
- **Interactive Lab**: Drag and drop compounds to perform chemical reactions
- **Achievement System**: Unlock badges and rewards for completing milestones
- **Progress Tracking**: Monitor your discovery progress and reaction count
- **Sound Effects**: Immersive audio feedback for discoveries and reactions

### 🧬 Chemistry Content
- **40+ Compounds**: Including elements, acids, bases, salts, gases, and organic compounds
- **Chemical Reactions**: Realistic reaction recipes with proper input/output compounds
- **Category System**: Organized by element types (Element, Acid, Base, Salt, Gas, Organic, Mineral)
- **Rarity System**: Common, Uncommon, Rare, Epic, and Legendary compounds

### 🎨 User Interface
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Beautiful gradient backgrounds with animated elements
- **Tab Navigation**: Lab, Elements, Recipes, and Badges sections
- **Interactive Cards**: Hover effects and visual feedback for compound cards

## 🚀 Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/DetrojaRadhey/virtual_chemistry_lab

# Navigate to the project directory
cd <directory name>

# Install dependencies
npm install

# Start the development server
npm run dev
```

The application will be available at `http://localhost:8080`

### Build for Production

```bash
# Build the project
npm run build

# Preview the production build
npm run preview
```

## 🛠️ Technologies Used

- **Frontend Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized builds
- **Styling**: Tailwind CSS for utility-first styling
- **UI Components**: shadcn/ui for beautiful, accessible components
- **Icons**: Lucide React for consistent iconography
- **Audio**: Web Audio API for immersive sound effects

## 🎯 Game Sections

### 🧪 Lab Tab
- **Element Inventory**: View discovered compounds with drag-and-drop functionality
- **Reaction Lab**: Interactive flask for performing chemical reactions
- **Real-time Feedback**: Immediate results and sound effects for reactions

### 🔬 Elements Tab
- **Complete Discovery**: Browse all available compounds (discovered and locked)
- **Search & Filter**: Find specific compounds by name, symbol, or category
- **Detailed Information**: View compound properties and synthesis hints

### 📚 Recipes Tab
- **Reaction Guide**: Complete list of all possible chemical reactions
- **Progress Tracking**: See which reactions you've mastered
- **Visual Indicators**: Clear status for completed vs. locked reactions

### 🏆 Badges Tab
- **Achievement System**: Unlock badges for various milestones
- **Progress Tracking**: Monitor your progress toward different achievements
- **Rewards**: Earn points and recognition for your chemistry mastery

## 🎮 How to Play

1. **Start with Elements**: Begin by exploring the Elements tab to discover basic compounds
2. **Perform Reactions**: Use the Lab tab to drag compounds into the reaction flask
3. **Discover New Compounds**: Successful reactions unlock new compounds
4. **Complete Achievements**: Earn badges by reaching discovery milestones
5. **Master Chemistry**: Progress through levels as you discover more compounds

## 🎨 Customization

### Adding New Compounds
Edit `src/data/compounds.ts` to add new chemical compounds:

```typescript
{
  id: 'unique_id',
  name: 'Compound Name',
  symbol: 'CN',
  category: 'Element|Acid|Base|Salt|Gas|Organic|Mineral',
  rarity: 'common|uncommon|rare|epic|legendary',
  description: 'Compound description',
  mw: 100.0,
  points: 10,
  discovered: false,
  synthesisHint: 'How to synthesize this compound'
}
```

### Adding New Reactions
Edit `src/data/compounds.ts` to add new chemical reactions:

```typescript
{
  id: 'reaction_id',
  name: 'Reaction Name',
  description: 'Reaction description',
  inputs: ['compound_id_1', 'compound_id_2'],
  output: 'product_compound_id'
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- Chemistry educators and students for inspiration
- The React and Vite communities for excellent tooling
- shadcn/ui for beautiful component library
- Lucide for comprehensive icon set

---

**Made with ❤️ for chemistry education**
