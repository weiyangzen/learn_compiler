# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryCopyInitializationCheck.h

## Purpose
This public declaration detects local copy initialization from existing objects when a const reference would avoid a copy. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 70 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"clang/AST/Decl.h"`
- declares `class UnnecessaryCopyInitializationCheck : public ClangTidyCheck`
- stores state/configuration fields: `const bool IssueFix;`; `const bool IsVarUnused;`; `const bool IsVarOnlyUsedAsConst;`; `const std::vector<StringRef> AllowedTypes;`; `const std::vector<StringRef> ExcludedContainerTypes;`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"clang/AST/Decl.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `UnnecessaryCopyInitializationCheck` behavior and module registration includes this header.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryCopyInitializationCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
