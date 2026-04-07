# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Terminal TUI (Recommended for CLI work)
- `npm start` or `npm run claude-code-tudou` - Launch interactive TUI interface
- `node ./bin/claude-code-tudou -p "your prompt"` - Execute single prompt in headless mode
- `bun run src/entrypoints/cli.tsx` - Direct Bun execution (when Bun is installed)

### Desktop Electron App
- `npm run desktop` - Build Vue renderer and launch Electron app
- `npm run desktop:dev` - Start concurrent Vite dev server + Electron for live UI development
- `npm run desktop:build` - Build production Vue renderer only

### Environment Setup
- `cp .env.example .env` - Create environment file
- Edit `.env` to set `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN`
- Optional: Configure `ANTHROPIC_BASE_URL` for custom endpoints, `ANTHROPIC_MODEL` for model selection

### Dependency Management
- `npm install` - Install all dependencies (including Electron and Bun-compatible types)
- `npx tsc --noEmit` - TypeScript type checking
- `bun install` - Alternative Bun-based installation (when using Bun runtime)

## Code Architecture

### Core Layers
- **`bin/`**: Contains `claude-code-tudou` entrypoint script that resolves Bun runtime and launches the CLI
- **`src/`**: Main TypeScript codebase shared between TUI and desktop:
  - `entrypoints/`: CLI entry logic (`cli.tsx`)
  - `tools/`: Agent core implementations (BashTool, FileEditTool, Grep/GlobTool, etc.)
  - `services/`: API communication layers (Anthropic, OpenRouter, MCP, LSP)
  - `ink/`: Custom terminal renderer based on React Ink
  - `bridge/`: IPC layer for Electron desktop communication
  - `assistant/`: Session history and agent loop logic
  - `commands/`: Built-in command implementations (slash commands, agent skills, etc.)

### Desktop Implementation
- **`desktop/`**: Electron + Vue 3 frontend
  - `main.cjs`: Electron main process handling window creation and IPC
  - `renderer/`: Vite-powered Vue 3 UI consuming MCP bridge from core CLI
  - Communication: JSON-based IPC over stdin/stdout between Electron main and core CLI

### Key Integration Points
- The core CLI (`src/entrypoints/cli.tsx`) is completely agnostic to output destination
- When launched via `npm run desktop`, Electron pipes CLI output to Vue renderer
- When launched via terminal, output goes directly to stdout/stderr
- Shared services (API clients, tool implementations) are imported by both TUI and desktop paths

### Stub Files
- **`stubs/`**: Contains placeholder files preventing Bun loader crashes on missing resources
- These are resolved at runtime and should not be modified unless adding new required assets

## Environment Variables
Critical variables for `.env`:
- `ANTHROPIC_API_KEY` - Primary authentication (Anthropic or compatible services)
- `ANTHROPIC_AUTH_TOKEN` - Alternative authentication method
- `ANTHROPIC_BASE_URL` - Custom endpoint for proxies or self-hosted compatible APIs
- `ANTHROPIC_MODEL` - Default model (e.g., `claude-3-7-sonnet-latest`)
- `CLAUDE_CONFIG_DIR` - Configuration storage location (defaults to `~/.claude`)
- `DISABLE_TELEMETRY` - Set to `1` to disable anonymous data collection

## Workflow Notes
- No automated test suite exists; validate changes via manual execution
- For CLI changes: test with `npm start` and verify TUI interactions
- For desktop changes: use `npm run desktop:dev` for rapid iteration
- Environment changes require restarting the application
- MCP server connections are configured via services layer; examine `src/services/` for protocol implementations