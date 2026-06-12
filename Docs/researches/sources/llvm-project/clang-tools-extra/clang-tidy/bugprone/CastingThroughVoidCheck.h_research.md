# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CastingThroughVoidCheck.h

Purpose
- Declares the C++ clang-tidy check for unsafe or redundant casts through `void*`.

Important APIs/data structures
- Defines `CastingThroughVoidCheck` with matcher/check overrides, C++ language support, and `TK_IgnoreUnlessSpelledInSource`.

Control flow
- Construction is trivial; behavior lives in implementation.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by module registration.

Risks
- Traversal and C++ gating are part of behavior; changing either affects diagnostics.

Test/build signals
- Build validates declarations; tests validate language gating and traversal behavior.
