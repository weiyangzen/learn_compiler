# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CopyConstructorMutatesArgumentCheck.h

Purpose
- Declares the C++ check for mutation of copied source objects.

Important APIs/data structures
- Class overrides language support, matcher registration, and check.

Control flow
- Construction is trivial; no persistent options.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by `BugproneTidyModule.cpp`.

Risks
- No traversal override, so implicit AST behavior follows clang-tidy defaults.

Test/build signals
- Build and C++ diagnostic tests validate it.
