# Research: sources/llvm-project/clang/test/AST/ast-dump-coroutine.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-coroutine.cpp`
Purpose: validates explicit vs implicit AST nodes in coroutine lowering. With `Inputs/std-coroutine.h`, `Task::promise_type`, `test()`, and `test2()` check that source-written `co_await`/`co_return` are not marked implicit while compiler-synthesized promise setup, initial suspend, and implicit `CoreturnStmt` are. Integration is coroutine semantic lowering; risk is sensitive to coroutine transformation internals and helper AST node ordering.
