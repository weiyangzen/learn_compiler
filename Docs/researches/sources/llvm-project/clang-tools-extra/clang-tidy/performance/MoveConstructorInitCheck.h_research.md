# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/MoveConstructorInitCheck.h

## Purpose
This public declaration detects move constructors that copy base classes or members instead of moving them in the initializer list. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 33 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`
- declares `class through`
- declares `class MoveConstructorInitCheck : public ClangTidyCheck`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `MoveConstructorInitCheck` behavior and module registration includes this header.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/MoveConstructorInitCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
