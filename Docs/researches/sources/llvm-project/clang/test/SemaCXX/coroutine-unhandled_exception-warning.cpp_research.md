# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-unhandled_exception-warning.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-unhandled_exception-warning.cpp`
Purpose: warning-only test for promises missing `unhandled_exception()` when exceptions are disabled. `promise_void` intentionally omits the member, and the warning is expected unless `-Wno-coroutine-missing-unhandled-exception` is passed via `DISABLE_WARNING`. Integration role is diagnostic gating by language options and warning group.
