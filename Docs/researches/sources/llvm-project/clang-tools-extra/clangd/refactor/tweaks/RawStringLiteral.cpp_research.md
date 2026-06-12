# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/RawStringLiteral.cpp

## Purpose

Implements the refactor that converts an ordinary C++ string literal into a raw string literal when doing so improves readability.

## Important APIs and Data Structures

`RawStringLiteral`, `isFeatureAvailable()`, `isNormalString()`, `needsRaw()`, and `canBeRaw()` define availability and safety. The selected `StringLiteral` is stored in `Str`.

## Control Flow

`prepare()` requires C++11, a selected ordinary non-macro string token, content containing quotes/newlines/tabs, and raw-string-compatible bytes. `apply()` replaces the selected literal with `R"(... )"` style raw spelling using clang tooling replacements.

## Dependencies

Depends on `ParsedAST`, clang `StringLiteral`, source locations, language options, and `tooling::Replacement`.

## Integration Points

Exposed through clangd's tweak registry as a refactor code action.

## Risks

The delimiter is fixed to empty `R"(...)"`, so strings containing `)"` are rejected. Encodings other than ordinary strings, macro strings, and non-printable content are out of scope.

## Test and Build Signals

Signals are tweak tests for C++ standard gating, macro rejection, ordinary string detection, escaping behavior, and replacement validity.
