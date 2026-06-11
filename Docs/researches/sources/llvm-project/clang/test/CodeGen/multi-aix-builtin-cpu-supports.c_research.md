# Research: sources/llvm-project/clang/test/CodeGen/multi-aix-builtin-cpu-supports.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/multi-aix-builtin-cpu-supports.c`
Purpose: tests AIX lowering of `__builtin_cpu_supports`. `main` reads some features from `_system_configuration`, others via `getsystemcfg`, and treats some as always true/false constants. Integration role is target/OS-specific builtin expansion; risk is wrong struct offsets or getsystemcfg keys.
