# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/NoAssemblerCheck.h

## Purpose
This public declaration detects inline assembler constructs that reduce portability. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 30 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`
- declares `class NoAssemblerCheck : public ClangTidyCheck`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `NoAssemblerCheck` behavior and module registration includes this header.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/NoAssemblerCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
