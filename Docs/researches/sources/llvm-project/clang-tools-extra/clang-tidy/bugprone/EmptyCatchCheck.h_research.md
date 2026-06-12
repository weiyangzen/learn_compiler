# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/EmptyCatchCheck.h

Purpose
- Declares the empty-catch check and its options.

Important APIs/data structures
- Stores ignored keyword and allowed exception configuration, overrides matcher/check/storeOptions.

Control flow
- Constructor parses options in implementation.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- Option defaults and matching semantics are externally visible.

Test/build signals
- Build and option tests validate it.
