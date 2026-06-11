# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-dwarf-O2.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dwarf-O2.cpp`
- Purpose: debug info regression ensuring optimized coroutine resumes still expose `__coro_frame`.
- Key items: `ScalarAwaiter`, coroutine `f`, `-debug-info-kind=limited -dwarf-version=5 -O2`; checks `dbg_value` for `__coro_frame`.
- Role/risk/study: integration point between coroutine splitting and DWARF variable location tracking.
