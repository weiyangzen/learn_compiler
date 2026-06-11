# Research: sources/llvm-project/clang/test/Sema/builtin-cpu-supports.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-cpu-supports.c`
Purpose: target-specific validation for `__builtin_cpu_supports`, `__builtin_cpu_is`, and `__builtin_cpu_init`. Important cases cover invalid literal names, non-literal args, x86 microarchitecture level strings, unsupported builtin usage on AArch64, loose warnings on RISC-V, and PowerPC CPU-name validation. Integration role: keeps CPU-query builtins aligned with per-target feature/name tables.
