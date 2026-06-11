# Research: sources/llvm-project/clang/test/CodeGen/aix-builtin-cpu-supports.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/aix-builtin-cpu-supports.c`
Purpose: large matrix test for AIX `__builtin_cpu_supports`, covering constant true/false features, `_system_configuration` bit/field probes, and `getsystemcfg` syscall-based checks. Important symbols/config: `CHECKOP/OPRT/OPMASK/SYSCONF/SYSCALL`, feature names like `altivec`, `htm`, `mma`, `arch_*`, and the declared `_system_configuration` layout; integration is frontend feature-name mapping to AIX runtime capability sources. Risks/study notes: there are multiple lowering strategies in one file, so layout offsets, masks, and comparison operators all matter and can drift independently.
