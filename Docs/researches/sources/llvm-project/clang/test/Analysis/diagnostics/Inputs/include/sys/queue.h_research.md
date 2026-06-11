# Research: sources/llvm-project/clang/test/Analysis/diagnostics/Inputs/include/sys/queue.h

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/Inputs/include/sys/queue.h`
Minimal system-style header with `FREE_POINTER(x)` around `free(x)`. It exists solely to let diagnostics tests recognize and suppress warnings originating from a system macro.
