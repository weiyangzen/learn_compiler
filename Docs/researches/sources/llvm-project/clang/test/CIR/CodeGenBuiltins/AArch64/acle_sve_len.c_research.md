# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/AArch64/acle_sve_len.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/AArch64/acle_sve_len.c`
Purpose: verifies lowering of `svlen_*` ACLE builtins to `vscale * lane_count` computations for scalable SVE vectors.

Important symbols/configuration: same SVE setup/macros as other ACLE tests; functions cover `u8/s8/u16/s16/f16/bf16/u32/s32/f32/u64/s64/f64`. CIR checks `cir.call_llvm_intrinsic "vscale"` plus constant multiplies; LLVM checks `@llvm.vscale.i64()`.

Dependencies/integration role: depends on `<arm_sve.h>` and the frontend’s knowledge of per-type scalable lane counts. It ensures CIR uses structural vector-type information instead of materializing ad hoc runtime helpers.

Risks/study notes: this is a shape test for length calculation only, not data movement. The generated multiply constants (`16/8/4/2`) are the ABI-critical facts to track if SVE type modeling changes.
