# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/UseStdMoveCheck.h

## Purpose
This public declaration detects rvalue-reference parameters that are forwarded as lvalues and should be wrapped in std::move. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 35 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"clang/Analysis/CFG.h"`
- declares `class UseStdMoveCheck : public ClangTidyCheck`
- stores state/configuration fields: `llvm::DenseMap<const FunctionDecl *, std::unique_ptr<CFG>> CFGCache;`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"clang/Analysis/CFG.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `UseStdMoveCheck` behavior and module registration includes this header.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/UseStdMoveCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
