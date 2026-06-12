# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ChainedComparisonCheck.h

Purpose
- Declares the chained-comparison check and its macro-suppression option.

Important APIs/data structures
- Class stores `const bool IgnoreMacros` and overrides matcher/check/storeOptions/traversal.

Control flow
- Constructor parses options in `.cpp`; matcher lifecycle is standard.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- Option defaults and storage names must stay synchronized with documentation/tests.

Test/build signals
- Build plus option serialization tests validate the interface.
