# Research: sources/llvm-project/clang/test/Sema/riscv-vector-float16-check.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-vector-float16-check.c`
Feature-gating test for RVV `vfloat16*` and tuple types when `zfh` is present but `zvfh/zvfhmin` is not. It expects every use site, declaration, and return to diagnose missing vector half-float support. This is target-feature enforcement for RVV typedefs.
