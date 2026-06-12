# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ForwardDeclarationNamespaceCheck.h

Purpose
- Declares the forward-declaration namespace consistency check.

Important APIs/data structures
- Stores `llvm::StringMap<std::vector<const CXXRecordDecl *>>` for definitions and declarations grouped by name.
- Stores `llvm::SmallPtrSet<const Type *, 16> FriendTypes`.
- Overrides `registerMatchers()`, `check()`, and `onEndOfTranslationUnit()`.

Control flow
- Constructor initializes clang-tidy base; implementation populates state during matching and reports after the translation unit is complete.

Dependencies
- Depends on `ClangTidyCheck.h` and Clang declaration types as needed.

Integration points
- Included by bugprone module.

Risks
- Stateful checks must avoid cross-TU leakage and handle redeclaration chains carefully; this state is per check instance.

Test/build signals
- Build and namespace diagnostic tests validate it.
