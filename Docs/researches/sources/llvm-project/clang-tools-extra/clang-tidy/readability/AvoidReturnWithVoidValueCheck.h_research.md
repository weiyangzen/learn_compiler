# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidReturnWithVoidValueCheck.h

## Purpose
This public declaration detects return statements that return a void expression from a void function. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 43 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`
- declares `class AvoidReturnWithVoidValueCheck : public ClangTidyCheck`
- stores state/configuration fields: `bool IgnoreMacros;`; `bool StrictMode;`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `AvoidReturnWithVoidValueCheck` behavior and module registration includes this header.

## Risks
- option-controlled macro suppression changes diagnostic coverage and must be tested in both modes.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidReturnWithVoidValueCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
