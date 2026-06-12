# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BranchCloneCheck.h

Purpose
- Declares `BranchCloneCheck`, a clang-tidy check for repeated branch bodies and identical ternary arms.

Important APIs/data structures
- Defines `BranchCloneCheck : ClangTidyCheck`.
- Overrides `registerMatchers()`, `check()`, and `getCheckTraversalKind()`.

Control flow
- Constructor is trivial; implementation provides all matcher and comparison logic.
- Traversal kind returns `TK_IgnoreUnlessSpelledInSource` to avoid implicit AST noise in clone matching.

Dependencies
- Includes `../ClangTidyCheck.h` and uses `std::optional<TraversalKind>` from the tidy interface.

Integration points
- Consumed by `BugproneTidyModule.cpp` for `bugprone-branch-clone` registration.

Risks
- Header-level traversal choice is part of the check contract; changing it can affect many false-positive/false-negative cases.

Test/build signals
- Build validates the declaration; behavior tests should be sensitive to traversal and implicit node handling.
