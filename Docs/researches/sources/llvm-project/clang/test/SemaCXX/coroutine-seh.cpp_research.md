# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-seh.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-seh.cpp`
Purpose: target-specific rejection of SEH `__try`/`__except` inside a coroutine on Windows MSVC when C++ exceptions are enabled. The coroutine is formed by `co_return` in `SEH_used()`, and the diagnostic points back to the coroutine use site. Integration role is platform-ABI restriction enforcement.
