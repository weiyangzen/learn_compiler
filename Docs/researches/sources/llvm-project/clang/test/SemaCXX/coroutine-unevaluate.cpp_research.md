# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-unevaluate.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-unevaluate.cpp`
Purpose: forbids `co_await` and `co_yield` in unevaluated contexts. Important cases are `decltype`, `sizeof`, and braced-init-list template arguments inside lambdas; all should diagnose despite otherwise valid coroutine scaffolding. Integration role is context checking for coroutine keywords before lowering.
