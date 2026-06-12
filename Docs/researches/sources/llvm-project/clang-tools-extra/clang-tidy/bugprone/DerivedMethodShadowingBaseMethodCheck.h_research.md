# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DerivedMethodShadowingBaseMethodCheck.h

Purpose
- Declares the derived-method shadowing check.

Important APIs/data structures
- Class overrides matcher/check, C++ language support, and spelled-source traversal.

Control flow
- Constructor declaration is non-inline but has no special state.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by module registration.

Risks
- Traversal choice and C++ gate are core behavior.

Test/build signals
- Build and diagnostic tests validate it.
