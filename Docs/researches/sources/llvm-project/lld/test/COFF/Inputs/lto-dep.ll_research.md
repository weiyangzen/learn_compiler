# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-dep.ll

## Purpose
Simple LLVM IR dependency module defining public `foo` and internal `internal`. It supports tests around LTO dependency files or symbol visibility.

## Important APIs/Data Structures
Uses x86_64 Windows MSVC target, `define void @foo()`, and `define internal void @internal()`.

## Control Flow
LTO compiles both functions, but only `foo` is externally visible. Dependency or symbol-list outputs can distinguish public from internal definitions.

## Dependencies
Depends on LLVM IR parsing, LTO visibility handling, and lld's dependency/emitted symbol reporting paths.

## Integration Points
Used by COFF LTO dependency tests that need a stable public symbol and an internal symbol in one module.

## Risks
Changing `internal` visibility would alter dependency and public-symbol expectations. Optimizer passes may drop unused internals depending on parent test flags.

## Test/Build Signals
Expected signals include `foo` in public link output and dependency/cache output reflecting the module without unexpected undefined symbols.

