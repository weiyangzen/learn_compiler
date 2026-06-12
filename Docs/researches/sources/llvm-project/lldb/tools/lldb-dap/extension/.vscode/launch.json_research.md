# Research: sources/llvm-project/lldb/tools/lldb-dap/extension/.vscode/launch.json

## Purpose

`.vscode/launch.json` defines the local VS Code launch configuration for developing and debugging the lldb-dap extension. It starts an Extension Host instance with the current workspace as the extension under development.

## Important APIs and Data Structures

- Top-level `version` is `0.2.0`, the VS Code launch configuration schema version.
- The single configuration is named `Run Extension`.
- `type: "extensionHost"` and `request: "launch"` launch a VS Code extension host.
- `runtimeExecutable: "${execPath}"` uses the current VS Code executable.
- `args` passes `--extensionDevelopmentPath=${workspaceFolder}`.
- `outFiles` points to `${workspaceFolder}/out/**/*.js` for compiled JavaScript sourcemap resolution.
- `preLaunchTask` runs the npm `watch` script before launch.

## Control Flow

When a developer chooses `Run Extension`, VS Code starts the configured prelaunch watch task, then launches an extension host process with the workspace folder loaded as the development extension. Breakpoints in TypeScript map to generated JavaScript under `out`.

## Dependencies

This file depends on VS Code's extension-host debug adapter, npm scripts from the extension package, a working TypeScript compilation output directory, and the task named by `preLaunchTask` in `.vscode/tasks.json`.

## Integration Points

It integrates directly with `.vscode/tasks.json`, the extension's `npm run watch` script, and the generated `out` directory. It is a developer workflow file rather than part of lldb-dap runtime protocol behavior.

## Risks

If `npm run watch` is missing, broken, or never reaches its background-ready signal, launching the extension host can fail or hang. If compiled files are emitted outside `out`, breakpoints may not bind. The configuration assumes the workspace folder is the extension root.

## Test and Build Signals

Signals include the watch task starting successfully, the Extension Host window opening, compiled JavaScript appearing under `out`, and source breakpoints binding while debugging extension code.
