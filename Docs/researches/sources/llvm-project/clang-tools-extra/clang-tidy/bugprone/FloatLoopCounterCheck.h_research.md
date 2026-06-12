# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/FloatLoopCounterCheck.h

Purpose
- Declares the floating loop counter check.

Important APIs/data structures
- Class overrides matcher registration and check.

Control flow
- Trivial construction.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- No language gate means behavior follows matcher availability in C/C++.

Test/build signals
- Build and loop-pattern tests validate it.
