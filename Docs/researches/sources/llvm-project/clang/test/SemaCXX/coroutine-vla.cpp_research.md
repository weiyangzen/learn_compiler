# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-vla.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-vla.cpp`
Purpose: verifies VLAs are rejected inside coroutines and coroutine lambdas but accepted in ordinary functions. `foo` and the lambda each declare `int array[n]` before `co_return`, which should trigger the coroutine-specific VLA diagnostic. Integration role is enforcing VLA prohibition after coroutine detection.
