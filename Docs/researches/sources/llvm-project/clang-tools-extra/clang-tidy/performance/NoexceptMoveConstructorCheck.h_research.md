# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptMoveConstructorCheck.h

## Purpose
This public declaration checks move constructors and move assignment operators for missing noexcept specifications. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 41 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"NoexceptFunctionBaseCheck.h"`
- declares `class NoexceptMoveConstructorCheck : public NoexceptFunctionBaseCheck`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"NoexceptFunctionBaseCheck.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `NoexceptMoveConstructorCheck` behavior and module registration includes this header.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptMoveConstructorCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
