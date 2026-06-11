# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-win32x86.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-win32x86.cpp`
Purpose: target-gated warning that coroutines are unsupported on 32-bit x86 MSVC ABI. The only interesting semantic event is `co_return` in `f()`, which triggers the warning rather than a hard error. Integration role is unsupported-target reporting.
