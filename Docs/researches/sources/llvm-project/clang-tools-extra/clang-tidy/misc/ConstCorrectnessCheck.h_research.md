# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConstCorrectnessCheck.h

## Purpose
Declares the clang-tidy check class for `misc-const-correctness`, which warns when variables could safely be declared `const`.

## Important APIs/Data Structures
`ConstCorrectnessCheck` derives from `ClangTidyCheck` and overrides `isLanguageVersionSupported`, `storeOptions`, `registerMatchers`, and `check`. Private helpers include `registerScope` and `isMutated`. State includes `DenseMap` scope-to-`ExprMutationAnalyzer` cache, template diagnostic deduplication, memoized parameter analyzer state, and const option flags.

## Control Flow
The header defines a C++-only check contract. The implementation registers AST matchers, then uses cached mutation analysis during `check` to decide whether diagnostics and fix-its are valid.

## Dependencies
Includes clang-tidy base APIs, `clang/Analysis/Analyses/ExprMutationAnalyzer.h`, and LLVM `DenseSet`. It forward-uses clang AST matcher types through inherited virtual methods.

## Integration Points
Used by `ConstCorrectnessCheck.cpp` and registered in `MiscTidyModule.cpp`. Options stored in private members are exposed through clang-tidy configuration.

## Risks
The public contract is narrow, but cache lifetime and mutable analysis state must match translation-unit processing. C++-only language gating is important because C const semantics differ.

## Test/Build Signals
Build should confirm the header exposes all override declarations needed by the implementation. Tests should exercise option storage and C/C++ language gating.
