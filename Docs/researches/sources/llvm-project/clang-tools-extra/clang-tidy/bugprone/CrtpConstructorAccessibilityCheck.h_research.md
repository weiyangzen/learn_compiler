# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CrtpConstructorAccessibilityCheck.h

Purpose
- Declares the CRTP constructor accessibility check.

Important APIs/data structures
- Class overrides matcher/check and implements language support in `.cpp`.

Control flow
- Construction is trivial.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by module registration.

Risks
- Language support is declared separately from definition; mismatch would cause build/link issues.

Test/build signals
- Build and C++11 gating tests validate it.
