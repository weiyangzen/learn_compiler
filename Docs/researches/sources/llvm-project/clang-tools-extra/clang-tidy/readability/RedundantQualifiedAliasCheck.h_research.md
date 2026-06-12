# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantQualifiedAliasCheck.h

## Purpose
Declares the C++11 check that finds redundant qualified identity type aliases.

## Important APIs/Data Structures
`RedundantQualifiedAliasCheck` derives from `ClangTidyCheck`, supports C++11, requests `TK_IgnoreUnlessSpelledInSource`, overrides option storage, matcher registration, and checking, and stores `OnlyNamespaceScope`.

## Control Flow
The constructor reads the scope option; implementation registers alias matchers and emits source rewrites.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `RedundantQualifiedAliasCheck.cpp` and registered by `ReadabilityTidyModule.cpp`.

## Risks
The traversal policy is required for source-level alias rewrites. The option is immutable after construction.

## Test/Build Signals
Compile should validate C++11 gating and hook signatures. Runtime coverage belongs to alias rewrite tests.
