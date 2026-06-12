# Research: sources/llvm-project/clang-tools-extra/clangd/FeatureModule.h

## Purpose
Defines clangd's extension-module interface for vertical features that hook into LSP, server facilities, tweaks, AST builds, diagnostics, and shutdown.

## Important APIs and Data Structures
`FeatureModule` exposes lifecycle methods `initializeLSP()`, `initialize()`, `stop()`, `blockUntilIdle()`, `contributeTweaks()`, and `astListeners()`. `Facilities` provides `TUScheduler`, optional `SymbolIndex`, and `ThreadsafeFS`. `ASTListener` offers `beforeExecute()` and `sawDiagnostic()`. `FeatureModuleSet` owns modules, supports typed registration/lookup, and registry construction.

## Control Flow
Modules are created before the LSP server, connected to LSP during initialize, initialized with server facilities, receive hooks during server operation, then are stopped and drained during shutdown.

## Dependencies
Uses clang diagnostics/compiler forward declarations, clangd support callbacks/threading, LLVM JSON, `unique_function`, and LLVM `Registry`.

## Integration Points
This is the primary plugin-like extension seam inside clangd. Modules can register LSP methods, add code-action tweaks, observe AST builds, mutate diagnostics, and use scheduler/index/filesystem services.

## Risks
Modules are generally not thread-safe except where hooks specify asynchronous use. Duplicate typed modules are rejected. Destructors call shutdown methods, so implementations must make `stop()` and `blockUntilIdle()` idempotent.

## Test and Build Signals
Tests should cover typed lookup, duplicate typed registration, registry loading, lifecycle ordering, AST listener hooks, and shutdown idempotency.
