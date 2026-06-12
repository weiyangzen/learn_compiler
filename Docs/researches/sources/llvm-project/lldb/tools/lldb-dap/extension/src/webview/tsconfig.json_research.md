# Research: sources/llvm-project/lldb/tools/lldb-dap/extension/src/webview/tsconfig.json

## Purpose
Configures TypeScript checking for the extension webview code, separate from the Node-hosted extension code.

## Important APIs/Data Structures
The important structure is `compilerOptions`: `moduleResolution: node`, `module: esnext`, `target: es2017`, `strict: true`, `sourceMap: true`, `rootDir: .`, `outDir: out`, and `noEmit: true`. `include` covers the webview subtree with `./`.

## Control Flow
The `bundle-symbols-table-view` npm script invokes `tsc -p src/webview --noEmit` before esbuild bundles `symbols-table-view.ts` as an IIFE. This config type-checks browser/webview code but does not emit JavaScript itself.

## Dependencies
Depends on TypeScript and webview-facing typings/dependencies from `package.json`, including Tabulator typings and VS Code webview typings where referenced by source files.

## Integration Points
Integrates with the extension build pipeline through `package.json` scripts. It intentionally differs from the root extension `tsconfig.json` by using ES modules and excluding Node/CommonJS assumptions for browser bundle code.

## Risks
A mismatch between this target/module mode and esbuild's IIFE bundle can hide browser compatibility issues. `noEmit` means build success depends on a separate bundler step, so scripts must continue to run both checks and bundling.

## Test/Build Signals
Validated by `npm run bundle-symbols-table-view` and transitively by `npm run bundle-webview` and `npm run vscode:prepublish`. Type errors surface before bundling because the script runs `tsc` first.
