# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtin-cpu-unsupports-AIX-Os.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtin-cpu-unsupports-AIX-Os.c`
Purpose: OS-version gating test for `__builtin_cpu_is` and `__builtin_cpu_supports` on AIX 7.1. Role: ensures the frontend rejects these builtins before AIX 7.2, independent of CPU target.
