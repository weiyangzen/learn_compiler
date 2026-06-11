# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwmaccbf16-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwmaccbf16-out-of-range.c`
Purpose: same RM-range test pattern, but for BF16 widening multiply-accumulate. Important symbols/config: requires `+zvfbfwma` instead of half-precision FP features; uses `vbfloat16mf2_t`, `__bf16`, and `__riscv_vfwmaccbf16_{vv,vf}_f32m1_rm` plus policy variants. Dependencies/integration: guards feature-gated BF16 builtin emission in `<riscv_vector.h>`. Risks/study notes: especially useful because BF16 support is extension-specific and easier to mis-generate than baseline FP16 forms.
