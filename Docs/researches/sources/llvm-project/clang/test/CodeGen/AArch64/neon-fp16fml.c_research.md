# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-fp16fml.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-fp16fml.c`
Purpose: extensive coverage for Armv8.2-A FP16 fused multiply-add long intrinsics under `+fp16fml`, including low/high halves and lane/laneq indexed forms. Important symbols are `vfmlal*` and `vfmlsl*` families; checks expect calls to `llvm.aarch64.neon.fmlal`, `fmlsl`, `fmlal2`, and `fmlsl2`, with indexed forms first extracting one half-precision lane and splatting it into a vector of matching width. Dependencies are `arm_neon.h`, AArch64 target registration, `+v8.2a +neon +fp16fml`, and `mem2reg,sroa`; the verbose `bitcast` scaffolding comes from canonicalization around half vectors. Integration role: this is a key frontend-to-backend contract for mixed-precision accumulation, where half inputs accumulate into float outputs and low/high-half selection must stay exact. Risks/study notes: the indexed tests are especially brittle because they spell out repeated `extractelement`/`insertelement` sequences; conceptually, the important split is low/high source-half selection versus lane broadcast.
