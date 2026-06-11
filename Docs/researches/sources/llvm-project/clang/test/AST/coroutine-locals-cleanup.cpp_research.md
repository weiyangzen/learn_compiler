# Research: sources/llvm-project/clang/test/AST/coroutine-locals-cleanup.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/coroutine-locals-cleanup.cpp`
Checks AST cleanup structure around `co_await` inside `switch` cases. It verifies `ExprWithCleanups`, `CXXBindTemporaryExpr`, `MaterializeTemporaryExpr`, and awaiter calls are emitted in both cases for `Task::Awaiter`; this guards lifetime/cleanup lowering around coroutine temporaries.
