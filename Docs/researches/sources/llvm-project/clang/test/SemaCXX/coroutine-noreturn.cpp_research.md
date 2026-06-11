# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-noreturn.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-noreturn.cpp`
Purpose: warns that a coroutine function returning a coroutine handle-like object cannot be `[[noreturn]]` because it always returns a handle. `test2` shows a mere declaration with the same attribute is fine because it is not yet known to be a coroutine definition. Integration role is attribute diagnostics after coroutine classification.
