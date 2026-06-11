# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_scale.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_scale.c`
Purpose: tests predicated floating-point scale operations, both vector-exponent (`svscale_*`) and scalar-exponent splat (`svscale_n_*`) forms.

- Important symbols/config: `_z` uses an explicit `select` to zero inactive FP lanes before `llvm.aarch64.sve.fscale.*`; `_m` and `_x` pass operands through directly. Scalar `n_` forms are expanded with `insertelement` + `shufflevector` splats.
- Dependencies/integration: combines `svbool_t` conversion, integer exponent vectors (`svint16_t/svint32_t/svint64_t` or scalar ints), and the target intrinsic `llvm.aarch64.sve.fscale.*`.
- Risks/study notes: this file is richer than the simple wrappers and shows frontend construction of helper IR around the intrinsic. The zeroing `select` and scalar-to-vector splat logic are the main behavior to watch.
