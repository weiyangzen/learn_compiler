# Research: sources/llvm-project/clang-tools-extra/clangd/CompileCommands.h

## Purpose
This header declares compile-command manipulation utilities used to normalize compilation database entries for clangd parsing.

## Important APIs and Data Structures
`CommandMangler` stores optional clang path, resource directory, sysroot, system include extractor, and memoized resolved drivers. It exposes `forTests()`, `detect()`, and `operator()` to mutate a `tooling::CompileCommand` for a target file. `ArgStripper` exposes `strip()` and `process()` for semantically removing flags and their values. Its private `Rule` records option spelling, applicable modes, priority, and argument consumption. `printArgv()` renders argument arrays with quoting/escaping.

## Control Flow
Callers usually create a detected `CommandMangler` at startup and apply it to each compile command before building compiler invocations. Config compilation creates `ArgStripper` instances for `CompileFlags.Remove` entries, attaches them as compile-command edits, and `CommandMangler::operator()` invokes those edits. `printArgv()` is a utility for logs or diagnostics after command construction.

## Dependencies
The header depends on `GlobalCompilationDatabase.h` for `SystemIncludeExtractorFn`, clang tooling compile-command types, clangd threading memoization, LLVM string containers, and standard optional/vector/deque storage.

## Integration Points
This is the contract between clangd's compilation database layer, config system, system include extractor, and parser setup. `Compiler.cpp` later consumes the normalized command line to build a `CompilerInvocation`.

## Risks
`CommandMangler` mutates command lines in place, so callers must avoid sharing mutable commands unexpectedly. `ArgStripper` is movable but not copyable because it owns rule storage; config code uses shared ownership for compiled removers. `Rule` matching depends on generated clang option metadata and driver-mode detection, so unsupported compiler wrapper syntax may not be handled.

## Test and Build Signals
Compile checks cover API compatibility with tooling commands and extractor function types. Unit tests should exercise `CommandMangler::forTests()` hermetic behavior, host detection fallbacks, flag removal semantics, and argv printing.
