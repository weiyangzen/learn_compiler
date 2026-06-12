# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ComparePointerToMemberVirtualFunctionCheck.h

Purpose
- Declares the C++ check for unspecified comparisons of pointers to member virtual functions.

Important APIs/data structures
- Class overrides language support, matcher registration, and check callback.

Control flow
- Construction is trivial; analysis is in `.cpp`.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by the bugprone module.

Risks
- C++ language gate is essential because member pointers and virtual methods are C++ constructs.

Test/build signals
- Build and C++ diagnostic tests validate it.
