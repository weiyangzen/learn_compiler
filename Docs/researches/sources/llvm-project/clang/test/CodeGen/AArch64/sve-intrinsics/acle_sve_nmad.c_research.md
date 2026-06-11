# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmad.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmad.c`
- Purpose: Tests `svnmad*` floating negative multiply-add ACLE intrinsics, both vector and scalar-last-operand forms.
- Important symbols/config: Covers `f16/f32/f64`, predication modes `_z/_m/_x`, and `_n_` scalar forms; `_z` uses `select` to zero inactive lanes before fused op; `_x` checks lowering to `llvm.aarch64.sve.fnmla.u.*` with operand reordering instead of direct `fnmad`.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.fnmad.*`, `llvm.aarch64.sve.fnmla.u.*`, `convert.from.svbool`, and scalar splat IR.
- Integration role: Verifies Clang’s semantic normalization for negative fused multiply-add, especially the alternate intrinsic chosen for `_x` forms and the scalar broadcast path.
- Risks: Operand order is semantically significant here; the `_x` checks are especially fragile because they validate a transformed equivalent form rather than a same-name intrinsic. Scalar splat IR may also change under optimization.
- Study notes: This file shows that ACLE names do not always map 1:1 to LLVM intrinsic names; `_x` can be lowered through a different fused intrinsic with swapped arguments.
