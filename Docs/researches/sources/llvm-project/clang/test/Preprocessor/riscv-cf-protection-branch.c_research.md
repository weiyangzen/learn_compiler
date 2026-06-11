# Research: sources/llvm-project/clang/test/Preprocessor/riscv-cf-protection-branch.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-cf-protection-branch.c`
Purpose: verifies RISC-V predefines for branch control-flow protection. It exercises `-fcf-protection=branch|full`, `-mcf-branch-label-scheme=unlabeled|func-sig`, RV32/RV64, and both experimental `zicfilp1p0` and non-`-march`/`-emit-llvm` driver paths. Important symbols are `__riscv_landing_pad` and `__riscv_landing_pad_unlabeled`, with negative checks for unlabeled/func-sig macros when prerequisites are absent. Dependency/integration is pure driver+preprocessor behavior checked through `FileCheck`; risk is matrix drift because many near-duplicate RUN lines encode subtle enablement rules.
