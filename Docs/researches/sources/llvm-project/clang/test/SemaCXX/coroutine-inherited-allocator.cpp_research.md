# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-inherited-allocator.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-inherited-allocator.cpp`
Purpose: regression for promise types that inherit `operator new/delete` via `using` declarations from a base class. `Task::promise_type : PromiseBase` should compile cleanly and produce no diagnostics. Integration role is allocator/deallocator discovery through `UsingShadowDecl`.
