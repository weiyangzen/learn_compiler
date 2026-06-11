# Research: sources/llvm-project/clang/test/CIR/CodeGen/complex-builtins.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/complex-builtins.cpp`
Purpose: covers several complex-related builtins: `__builtin_choose_expr`, `__builtin_creal`, `__builtin_cimag`, and `__builtin_conjf`. Important symbols are `foo` through `foo4`; CIR uses `cir.complex.real`, `cir.complex.imag`, `cir.minus`, and `cir.complex.create`, while LLVM checks map to `extractvalue`, `fneg`, and aggregate reconstruction. Dependencies/integration: compares CIR lowering against OGCG’s more scalarized element-access pattern. Risks/study notes: the file is a compact reference for how CIR prefers whole-complex value ops, especially compared with OGCG’s explicit GEP/load/store expansion.
