# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ExceptionCopyConstructorThrowsCheck.h

Purpose
- Declares the C++ check for throwing exception copy constructors.

Important APIs/data structures
- Class overrides language support, matcher registration, and check.

Control flow
- Trivial construction; implementation handles all behavior.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- No options; policy changes require code changes.

Test/build signals
- Build and exception-spec tests validate it.
