# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DefaultOperatorNewOnOveralignedTypeCheck.h

Purpose
- Declares the pre-C++17 overaligned default operator new check.

Important APIs/data structures
- Class overrides language support, matcher registration, and check.

Control flow
- Language support returns `!LangOpts.CPlusPlus17`, making this relevant to C++ modes before aligned allocation support.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- The language predicate also returns true for non-C++ modes unless clang-tidy elsewhere prevents C++ AST constructs; this deserves awareness in tests/build expectations.

Test/build signals
- Build and language-mode tests validate it.
