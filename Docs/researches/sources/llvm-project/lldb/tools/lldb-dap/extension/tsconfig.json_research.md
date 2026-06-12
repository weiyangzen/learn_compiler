# Research: sources/llvm-project/lldb/tools/lldb-dap/extension/tsconfig.json

## Purpose
Configures TypeScript compilation for the main VS Code extension and unit tests, excluding webview code that has its own config.

## Important APIs/Data Structures
Important compiler options are `module: commonjs`, `target: es6`, `moduleResolution: node`, `strict: true`, `sourceMap: true`, `rootDir: .`, and `outDir: out`. `include` covers `src` and `test`; `exclude` omits `.vscode-test`, `node_modules`, and `src/webview`.

## Control Flow
`npm run compile` invokes `tsc -p ./` to emit extension/test JS into `out`. Other scripts may run `tsc --noEmit` before esbuild bundles `src/extension.ts`. Unit tests execute compiled test files from `out/test/unit`.

## Dependencies
Depends on TypeScript, Node typings, VS Code typings, and the extension source/test tree. Runtime code is bundled separately for VS Code, but tests rely on the emitted `out` tree.

## Integration Points
This config is the main type-safety gate for extension activation, commands, debug adapter factory/provider code, and unit tests. It coordinates with `package.json`'s `main` field and scripts.

## Risks
Changing module/target settings can break VS Code runtime compatibility or test execution. The separate webview exclusion means shared code must remain compatible with both configs if imported across boundaries.

## Test/Build Signals
Build signals are `npm run compile`, `npm run pretest`, `npm run unittest`, and extension bundling scripts. Type errors or missing test outputs are the primary failure modes.
