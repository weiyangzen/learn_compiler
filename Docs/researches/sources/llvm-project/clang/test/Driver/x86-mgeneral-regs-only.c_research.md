# Research: sources/llvm-project/clang/test/Driver/x86-mgeneral-regs-only.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-mgeneral-regs-only.c`
Base test for `-mgeneral-regs-only` feature stripping. It confirms command-line ordering effects and IR feature sets: plain GPR-only removes AVX/SSE/x87, but later `-mavx2` can reintroduce vector features. Useful study file for “last option wins” in x86 feature composition.
