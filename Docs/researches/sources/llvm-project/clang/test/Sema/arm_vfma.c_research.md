# Research: sources/llvm-project/clang/test/Sema/arm_vfma.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm_vfma.c`
Positive smoke test for VFP4/NEON fused multiply-add/subtract intrinsics on Thumbv7. `vfma_f32/vfmaq_f32/vfms_f32/vfmsq_f32` must all compile under `+neon +vfp4`. It is a minimal header/feature availability sentinel.
