# Vue-Ecom

A simple Vue 3 ecommerce application built with TypeScript and webpack, managed with pnpm. This app is configured as a Module Federation microfrontend that exposes the main App component.

## Features

- ⚡ Vue 3 with Composition API support
- 🔷 TypeScript for type safety
- 📦 Webpack 5 for bundling
- 🎨 CSS styling with hot reload
- 🚀 Fast development with webpack-dev-server
- 📱 Responsive design
- 🔧 Module Federation enabled - exposes App component as a microfrontend

## Project Structure

```
vue-ecom/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── index.ts            # Entry point for Module Federation
│   ├── bootstrap.ts        # Main application bootstrap
│   ├── App.vue            # Main Vue component
│   └── vue-shims.d.ts     # TypeScript declarations for .vue files
├── package.json           # Project dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── tsconfig.node.json     # Node.js TypeScript configuration
└── webpack.config.js      # Webpack configuration
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- pnpm (recommended package manager)

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   pnpm install
   ```

### Available Scripts

- `pnpm run dev` - Start development server
- `pnpm run serve` - Start development server and open browser
- `pnpm run build` - Build for production with type checking
- `pnpm run type-check` - Run TypeScript type checking

### Development

Start the development server:

```bash
pnpm run dev
```

The application will be available at `http://localhost:2001`

### Production Build

Build the application for production:

```bash
pnpm run build
```

The built files will be in the `dist/` directory.

## Module Federation

This application is configured as a Module Federation microfrontend with the following setup:

- **Remote Name**: `vueEcom`
- **Remote Entry**: `http://localhost:2001/remoteEntry.js`
- **Exposed Modules**:
  - `./App` - The main Vue application component

### Bootstrap Pattern

The application uses the bootstrap pattern to avoid "Shared module is not available for eager consumption" errors:
- `src/index.ts` - Entry point that dynamically imports the bootstrap
- `src/bootstrap.ts` - Main application code that uses shared modules

### CORS Configuration

The webpack dev server is configured with CORS headers to allow cross-origin requests from other microfrontends:
- `Access-Control-Allow-Origin: *` - Allows requests from any origin
- `Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS`
- `Access-Control-Allow-Headers: X-Requested-With, content-type, Authorization`

### Consuming this Remote

To consume this microfrontend in another application, configure the Module Federation plugin in the host application:

```javascript
new ModuleFederationPlugin({
  name: 'hostApp',
  remotes: {
    vueEcom: 'vueEcom@http://localhost:2001/remoteEntry.js'
  },
  shared: {
    vue: {
      singleton: true,
      requiredVersion: '^3.4.0'
    }
  }
})
```

Then import the component:

```javascript
const VueEcomApp = () => import('vueEcom/App')
```

## Technology Stack

- **Vue 3** - Progressive JavaScript framework
- **TypeScript** - Static type checking
- **Webpack 5** - Module bundler
- **ts-loader** - TypeScript loader for webpack
- **vue-loader** - Vue single-file component loader
- **CSS Loader** - CSS processing
- **HTML Webpack Plugin** - HTML file generation
- **webpack-dev-server** - Development server with hot reload

## Configuration

### TypeScript

The project uses TypeScript with strict type checking enabled. Configuration is in `tsconfig.json`.

### Webpack

Webpack is configured to:
- Bundle TypeScript and Vue files
- Process CSS files
- Provide hot module replacement in development
- Generate optimized builds for production

### Path Aliases

- `@/` - Points to the `src/` directory

## Browser Support

- Modern browsers that support ES2020
- Vue 3 requires browsers with native ES2015 support