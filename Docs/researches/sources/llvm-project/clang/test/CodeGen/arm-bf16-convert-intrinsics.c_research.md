# Research: sources/llvm-project/clang/test/CodeGen/arm-bf16-convert-intrinsics.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-convert-intrinsics.c`
Purpose: validates NEON bf16<->f32 conversion intrinsics across AArch64 and ARM hardfp/softfp ABIs. Key symbols are `vcvt_f32_bf16`, `vcvtq_{low,high}_f32_bf16`, `vcvt{,q_low,q_high}_bf16_f32`, `vcvth_bf16_f32`, and `vcvtah_f32_bf16`; checks show A64 often lowers to shifts/`fptrunc`, while A32 uses `llvm.arm.neon.vcvtfp2bf*` and softfp adds heavy integer/vector coercions. Dependencies are `<arm_neon.h>` plus `opt` cleanup passes; the main risk is brittle ABI-sensitive check patterns, especially around softfp packing and inactive/high-half lane assembly.
