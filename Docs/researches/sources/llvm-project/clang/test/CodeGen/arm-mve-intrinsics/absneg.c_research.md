# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/absneg.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/absneg.c`
Purpose: large MVE lowering suite for `vabsq`, `vnegq`, `vmvnq`, `vqabsq`, and `vqnegq`, including typed, polymorphic, masked `_m`, and masked-undef `_x` forms. Dependencies are `<arm_mve.h>`, `llvm.arm.mve.pred.i2v.*`, and predicated LLVM intrinsics for abs/neg/mvn/qabs/qneg; the checks also encode saturating edge cases like negating the minimum signed value. Major risk is predicate-width correctness and preserving the distinction between merge-with-inactive versus undef-on-false lanes.
