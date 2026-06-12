# Research: sources/llvm-project/lldb/tools/lldb-dap/extension/.vscode/tasks.json

## Purpose

`.vscode/tasks.json` defines VS Code tasks for compiling and watching the lldb-dap extension's TypeScript code through npm scripts. It supports both explicit builds and the background watch used by the launch configuration.

## Important APIs and Data Structures

- Top-level `version` is `2.0.0`, the VS Code tasks schema version.
- The `compile` task runs npm script `compile`, belongs to the build group, uses a dedicated terminal panel, hides automatic reveal, and uses the `$tsc` problem matcher.
- The `watch` task runs npm script `watch`, is marked background, is the default build task, uses a dedicated hidden panel, and uses the `$tsc-watch` problem matcher.

## Control Flow

Developers can run the build task to execute a one-shot TypeScript compile. The launch configuration starts the watch task as a background prelaunch task, and VS Code relies on the TypeScript watch problem matcher to know when initial compilation has completed and the task is ready.

## Dependencies

The tasks depend on npm, package scripts named `compile` and `watch`, TypeScript compiler output compatible with VS Code problem matchers, and VS Code's built-in `$tsc` and `$tsc-watch` matchers.

## Integration Points

This file integrates with `.vscode/launch.json` through the npm watch prelaunch task. It also integrates with VS Code's Problems panel so TypeScript diagnostics surface during extension development.

## Risks

If the npm scripts are renamed or removed, both manual builds and extension-host launch will fail. Incorrect background matcher output can leave VS Code waiting indefinitely or launching before compilation finishes. Hidden terminal reveal can make failures less obvious unless the Problems panel or task output is checked.

## Test and Build Signals

Signals include successful `npm run compile`, a long-running `npm run watch` task that reports readiness, TypeScript errors appearing through `$tsc` or `$tsc-watch`, and the launch configuration proceeding after the watch task's initial build.
