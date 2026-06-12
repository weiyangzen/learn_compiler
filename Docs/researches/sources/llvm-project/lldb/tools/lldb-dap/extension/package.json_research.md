# Research: sources/llvm-project/lldb/tools/lldb-dap/extension/package.json

## Purpose
Defines the VS Code extension manifest for LLDB DAP: package identity, build scripts, activation events, contributed settings, debugger schema, language grammar wiring, commands, menus, snippets, and the Modules debug view.

## Important APIs/Data Structures
Key data is JSON contributed through VS Code's extension API: `activationEvents` (`onDebug`, `onUri`), `main` (`./out/extension`), `contributes.configuration`, `contributes.debuggers`, `contributes.breakpoints`, `contributes.languages`, `contributes.grammars`, `contributes.commands`, `contributes.menus`, and `contributes.views`. The debugger schemas expose launch/attach attributes such as `program`, `pid`, `coreFile`, `sourceMap`, `platformName`, `platformUrl`, `debugAdapterExecutable`, `debugAdapterArgs`, `debugAdapterEnv`, `session`, `stdio`, `console`, and command arrays like `initCommands` and `terminateCommands`.

## Control Flow
VS Code loads the extension on debug or URI activation, then the bundled `out/extension.js` registers debug adapter behavior. User/workspace settings feed the debug configuration provider and adapter factory. The manifest also drives schema validation and completion for `launch.json`, populates initial configurations/snippets, enables breakpoints for supported languages, and exposes module-symbol commands and context menus when the extension sets matching context keys.

## Dependencies
Depends on VS Code `^1.90.0`, runtime `chokidar`, TypeScript/esbuild tooling, VS Code test packages, Tabulator for webview tables, and prettier. It references local assets and source outputs: `llvm-logo.png`, `syntaxes/disassembly.json`, `out/extension.js`, and bundled webview files.

## Integration Points
This is the contract between the TypeScript extension, VS Code, and the native `lldb-dap` executable. Settings such as `lldb-dap.executable-path`, `serverMode`, `connectionTimeout`, logging options, and debug adapter env/args must stay in sync with extension implementation and native CLI options. The `lldb.disassembly` language links to the TextMate grammar report in this group.

## Risks
Schema drift is the main risk: adding or renaming native/debugger options without updating the manifest breaks user validation and discoverability. Some settings are deprecated but still present, so removal can break existing configs. The manifest is long and duplicates many launch/attach properties, making inconsistent defaults or descriptions likely.

## Test/Build Signals
Build signals come from scripts: `npm run compile`, `npm run bundle-extension`, `npm run bundle-webview`, `npm run vscode:prepublish`, `npm run unittest`, and `npm run test`. Packaging uses `vsce package`; publishing uses `vsce` or `ovsx`. Unit tests consume compiled output under `out/test/unit`.
