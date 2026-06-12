# Research: sources/llvm-project/clang-tools-extra/clangd/Feature.cpp

## Purpose
Implements clangd version, platform, and compile-time feature string construction.

## Important APIs and Data Structures
`versionString()` delegates to `clang::getClangToolFullVersion("clangd")`. `platformString()` caches process and target triples. `featureString()` concatenates OS, debug/sanitizer, remote, XPC, tidy, and decision-forest flags through preprocessor conditionals.

## Control Flow
`platformString()` initializes a static string on first call, appending `; target=` when the default target differs from the host process triple. `featureString()` is mostly compile-time string literal concatenation.

## Dependencies
Uses clang version APIs, LLVM config macros, LLVM compiler/sanitizer macros, host target parser, and `Features.inc` macros.

## Integration Points
Feeds clangd version output, startup logs, and LSP server metadata.

## Risks
Preprocessor conditions must match actual build features. Missing generated macros can silently alter feature reporting if defaults are wrong elsewhere.

## Test and Build Signals
Tests should account for build-configuration variance. Smoke tests can check platform and version are stable strings and feature string includes expected disabled markers such as `-decision_forest` when applicable.
