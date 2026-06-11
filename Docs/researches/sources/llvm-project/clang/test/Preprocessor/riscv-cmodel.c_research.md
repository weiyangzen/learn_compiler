# Research: sources/llvm-project/clang/test/Preprocessor/riscv-cmodel.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-cmodel.c`
Purpose: validates code-model macros exposed by the RISC-V frontend. It maps default/`small`/`medlow` to `__riscv_cmodel_medlow`, `medium`/`medany` to `__riscv_cmodel_medany`, and `large` on RV64 non-PIC to `__riscv_cmodel_large`. Integration role is ensuring driver `-mcmodel` normalization reaches predefines consistently. Risk: only large-model coverage is RV64+`-fno-pic`, so unsupported combinations are intentionally untested here.
