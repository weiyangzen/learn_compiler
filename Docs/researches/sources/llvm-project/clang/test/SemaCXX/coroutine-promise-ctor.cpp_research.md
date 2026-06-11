# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-promise-ctor.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-promise-ctor.cpp`
Purpose: AST-dump regression for promise-constructor selection and “used” marking inside a coroutine. `GH78290::Gen::promise_type` has a variadic explicit constructor, and `FileCheck` asserts the constructor plus `initial_suspend`/`final_suspend` are marked used when `CoroutineBody()` contains reachable `co_await`. Integration role is AST correctness rather than user-facing diagnostics.
