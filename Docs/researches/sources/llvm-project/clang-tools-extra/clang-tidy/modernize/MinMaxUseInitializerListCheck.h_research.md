# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MinMaxUseInitializerListCheck.h

## Purpose
Declares the nested min/max initializer-list modernization check.

## Important APIs/data structures
`MinMaxUseInitializerListCheck` derives from `ClangTidyCheck`, stores `IgnoreNonTrivialTypes`, `IgnoreTrivialTypesOfSizeAbove`, and `IncludeInserter`, and overrides option storage, matcher registration, preprocessor callback registration, checking, language support, and traversal kind.

## Control flow
The implementation matches nested `std::min`/`std::max`, evaluates options, emits flattening fix-its, and registers include insertion for `<algorithm>`.

## Dependencies
Depends on `ClangTidyCheck` and `IncludeInserter`.

## Integration points
Enabled for C++11 and source-spelled traversal. Options tune semantic conservatism around copy cost.

## Risks
Option defaults are part of behavior: disabling them can produce fixes that copy expensive objects.

## Test/build signals
Tests should verify option persistence, C++11 gating, traversal behavior, and include style handling.
