# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/fullfp16.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/fullfp16.c`
- Purpose: tests unconstrained scalar full-FP16 intrinsics that need the `fullfp16` extension, with matching LLVM and CIR expectations.
- Configuration: `%clang_cc1_cg_arm64_neon -target-feature +fullfp16`; CIR-to-LLVM path uses `simplifycfg` because CIR currently introduces extra CFG noise.
- Important symbols: scalar helpers such as `vaddh_f16`, `vsubh_f16`, `vmulh_f16`, `vdivh_f16`, `vceqzh_f16`, `vabsh_f16`, `vabdh_f16`, `vrecpeh_f16`, `vrsqrteh_f16`, `vnegh_f16`, `vfmah_f16`, `vfmsh_f16`.
- Dependencies: `<arm_fp16.h>` rather than `<arm_neon.h>`; expected LLVM hooks include generic `llvm.fabs.f16`, `llvm.fma.f16`, plus AArch64-specific reciprocal/abs-diff intrinsics.
- Integration role: documents the scalar, extension-gated side of Arm FP16 support and confirms CIR and classic CodeGen agree after CFG cleanup.
- Risks: comments explicitly acknowledge temporary dependence on `simplifycfg`; once CIR improves, these checks may need rebaselining.
- Study notes: this file is valuable for distinguishing plain scalar FP16 builtins from vector NEON wrappers, even though both live under AArch64 codegen tests.
