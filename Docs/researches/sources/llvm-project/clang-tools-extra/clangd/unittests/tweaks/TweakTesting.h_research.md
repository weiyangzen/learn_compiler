# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/TweakTesting.h

## Purpose
Declares the shared clangd tweak testing fixtures and macros used by the tweak unit-test files.

## Important APIs/data structures
Provides `TweakTest`, `TweakTest::CodeContext`, `ExtraFiles`, `Header`, `FileName`, `ExtraArgs`, `Context`, `Index`, `apply`, `build`, `isAvailable`, `decorate`, `TweakResult`, `TweakWorkspaceTest`, `TWEAK_TEST`, `EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, and `TWEAK_WORKSPACE_TEST`.

## Control flow
The header defines the public fixture contract; implementation code builds ASTs, invokes tweaks, and maps status/edit results. Macros synthesize per-tweak fixture classes and iterate over annotated points/ranges.

## Dependencies
Depends on clangd `ParsedAST`, `TestWorkspace`, `SymbolIndex`, LLVM `Annotations`, `StringMap`, gtest, and gmock.

## Integration points
Used by virtually every clangd tweak test to connect annotated source snippets to production tweak IDs and selection handling.

## Risks
Macro or fixture API changes have broad test blast radius. The expected status strings are part of many tests' assertions.

## Test/build signals
Compilation of tweak tests validates fixture declarations; runtime tests validate availability and edit helper semantics.
