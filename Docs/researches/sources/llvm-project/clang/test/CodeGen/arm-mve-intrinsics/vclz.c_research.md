# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vclz.c

Source group: `group-005743-c34cc355f7ea`
Grouped report: `Docs/researches/groups/group-005743-c34cc355f7ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vclz.c`
Purpose: tests count-leading-zeros (`vclzq*`) and count-leading-sign-bits (`vclsq*`) lowering for MVE vectors, including masked `_m` and `_x` forms.

Important symbols/configuration: `RUN` lines use `+mve` rather than `+mve.fp`, showing these are integer MVE operations. Plain `vclzq_*` lowers to generic LLVM `llvm.ctlz.*` with `is_zero_undef = false`; plain `vclsq_*` lowers to target-specific `@llvm.arm.mve.vcls.*`. Predicated forms lower to `@llvm.arm.mve.clz.predicated.*` and `@llvm.arm.mve.cls.predicated.*`. `POLYMORPHIC` checks overloaded `vclzq`, `vclsq`, `*_m`, `*_x`.

Dependencies: `arm_mve.h`; generic LLVM `ctlz`; MVE predicate conversion intrinsic.

Integration role: validates that Clang selects generic IR where legal (`ctlz`) and target-specific MVE intrinsics where required (`vcls`), while preserving masked lane semantics.

Risks: split lowering path means regressions can come from either generic IR combining or MVE intrinsic selection. `_x` forms again rely on `undef` inactive lanes, which is semantically distinct from merge forms.

Study notes: useful contrast file for understanding when Arm MVE intrinsics map to generic LLVM operations versus dedicated `llvm.arm.mve.*` intrinsics.
