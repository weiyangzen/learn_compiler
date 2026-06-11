# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-ret-void.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-ret-void.cpp`
- Purpose: covers `co_await` + implicit `return_void`, explicit `co_return (void) expr`, and `return_value`.
- Key items: `coro1`, `coro2`, `A`, functions `f`, `f2`, `g`.
- Role/risk/study: study how discarded-value `co_return` still evaluates/destructs the operand before calling `return_void`.
