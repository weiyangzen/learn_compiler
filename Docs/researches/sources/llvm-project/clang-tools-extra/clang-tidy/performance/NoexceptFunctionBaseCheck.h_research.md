# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptFunctionBaseCheck.h

## Purpose
This public declaration provides the shared matcher and diagnostic machinery for performance noexcept checks. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 49 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"../utils/ExceptionSpecAnalyzer.h"`, `"clang/AST/Decl.h"`, `"llvm/ADT/StringRef.h"`
- declares `class NoexceptFunctionBaseCheck : public ClangTidyCheck`
- stores state/configuration fields: `static constexpr StringRef BindFuncDeclName = "FuncDecl";`; `utils::ExceptionSpecAnalyzer SpecAnalyzer;`

## Control flow
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"../utils/ExceptionSpecAnalyzer.h"`
- source-level include dependency `"clang/AST/Decl.h"`
- source-level include dependency `"llvm/ADT/StringRef.h"`
- depends on Clang AST matcher APIs for pattern detection.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired implementation is expected to define `NoexceptFunctionBaseCheck` behavior and module registration includes this header.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptFunctionBaseCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
