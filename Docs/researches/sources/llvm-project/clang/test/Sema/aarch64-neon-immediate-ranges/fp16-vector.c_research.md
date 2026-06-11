# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-vector.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-vector.c`
- Purpose: broad immediate-range coverage for FP16 vector/scalar multiply, extended multiply, fused multiply-accumulate, and conversion intrinsics.
- Important symbols/config: tests `vmul*`, `vmulx*`, `vfma*`, `vfms*`, `vfm[a/s]h*`, and `vcvt*_n_*` FP16 forms using both vector and scalar half-precision operands.
- Dependencies/integration: requires `+neon +v8.2a`, includes `<arm_fp16.h>`; integrates with NEON wrapper range metadata across many overloaded names.
- Risks/study notes: one comment notes `vcvtq_n_f16_u16` is covered elsewhere, so this file is intentionally partial; useful for comparing lane rules between vector and scalar-half forms.
