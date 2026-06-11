# Research: sources/llvm-project/clang/test/Analysis/diagnostics/false-positive-suppression.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/false-positive-suppression.c`
Ensures warnings from `sys/queue.h` macros are suppressed, even when wrapped by a user macro. The specific risk is double-free noise from system macro expansions leaking into user-visible diagnostics.
