# Research: sources/llvm-project/clang/test/CodeGenCXX/throw-expression-cleanup.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expression-cleanup.cpp`
Regression that `throw Error(X())` correctly destroys the temporary `X` on the EH path without spuriously freeing the exception object. The important sequence is constructing `Error`, invoking `__cxa_throw`, then landingpad cleanup calling `X::~X()`. This is a classic throw-cleanup correctness test.
