# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DanglingHandleCheck.h

Purpose
- Declares the dangling handle/view lifetime check.

Important APIs/data structures
- Stores parsed `HandleClasses` and prebuilt `IsAHandle` record matcher; declares variable and return matcher registration helpers.

Control flow
- Constructor initializes options and matcher; public `registerMatchers()` combines helper registrations.

Dependencies
- Depends on `ClangTidyCheck.h` and AST matcher types via declarations.

Integration points
- Included by the bugprone module.

Risks
- Keeping a matcher as a member ties it to parsed option data; option lifetime and copy behavior matter.

Test/build signals
- Build and option tests validate it.
