# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/AssignmentInSelectionStatementCheck.h

Purpose
- Declares the clang-tidy check class for `bugprone-assignment-in-selection-statement`.
- Documents that the check finds assignments inside selection statements and points to user-facing documentation.

Important APIs/data structures
- Defines `AssignmentInSelectionStatementCheck : ClangTidyCheck`.
- Overrides `registerMatchers()` and `check()`.

Control flow
- Construction delegates to `ClangTidyCheck` with the check name and context.
- All behavior is implemented in the `.cpp`; the header is the public interface consumed by module registration.

Dependencies
- Includes `../ClangTidyCheck.h` and relies on clang-tidy's matcher callback lifecycle.

Integration points
- Included by `BugproneTidyModule.cpp` so the bugprone module can register the check factory.
- Paired with `AssignmentInSelectionStatementCheck.cpp`, which provides matcher and diagnostic behavior.

Risks
- Interface is minimal; main risk is drift if implementation adds options or traversal behavior without updating the declaration.

Test/build signals
- Header correctness is validated by compiling the bugprone module and by tests that instantiate the registered check.
