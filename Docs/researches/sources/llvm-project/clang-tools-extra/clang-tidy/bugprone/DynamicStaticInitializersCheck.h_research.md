# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DynamicStaticInitializersCheck.h

Purpose
- Declares the dynamic static initializer check.

Important APIs/data structures
- Class overrides language support, matcher registration, and check.

Control flow
- Constructor is declared out of line; no options are stored here.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- Language predicate `LangOpts.CPlusPlus && !LangOpts.ThreadsafeStatics` scopes when the check is active.

Test/build signals
- Build and language/header tests validate it.
