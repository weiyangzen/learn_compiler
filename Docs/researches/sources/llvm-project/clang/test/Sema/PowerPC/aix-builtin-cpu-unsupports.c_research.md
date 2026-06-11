# Research: sources/llvm-project/clang/test/Sema/PowerPC/aix-builtin-cpu-unsupports.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/aix-builtin-cpu-unsupports.c`
Purpose: validates PowerPC AIX feature-string parsing for `__builtin_cpu_supports`. Important cases are invalid strings like `"aes"`, `"archpmu"`, `"ieee128"`, and `"vcrypto"`. Role: purely sema-side builtin argument validation.
