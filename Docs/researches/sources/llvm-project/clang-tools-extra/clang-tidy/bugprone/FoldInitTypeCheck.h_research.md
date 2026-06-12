# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/FoldInitTypeCheck.h

Purpose
- Declares the C++ fold-initializer type check.

Important APIs/data structures
- Defines `FoldInitTypeCheck : ClangTidyCheck`.
- Overrides C++ language support, matcher registration, and check callback.
- Declares private helper `doCheck(const BuiltinType &, const BuiltinType &, const ASTContext &, const CallExpr &)`.

Control flow
- Constructor is trivial; implementation owns all matcher construction and builtin type comparison.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by bugprone module.

Risks
- The helper signature ties the implementation to builtin-only checking; broadening to class/decimal/custom numeric types would require interface changes.

Test/build signals
- Build and standard algorithm-call tests validate it.
