# Research: sources/llvm-project/clang/test/Frontend/fixed_point_sub.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_sub.c`
Purpose: frontend codegen test for fixed-point subtraction across signed/unsigned, `_Accum`/`_Fract`, integer, `_Bool`, and `_Sat` cases. Key points: globals model type variants; functions like `ssub_*`, `usub_*`, `int_*`, `sat_*` assert LLVM IR widening, scaling shifts, truncation, and lowering to `llvm.{s,u}sub.sat`; main risk/study note is target- and padding-sensitive behavior, especially under `-fpadding-on-unsigned-fixed-point`.
