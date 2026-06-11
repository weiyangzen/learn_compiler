# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-fma.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-fma.c`
Purpose: covers non-fused multiply-add/subtract forms with scalar broadcast and lane selection, plus fused `vfmaq_n_f64`/`vfmsq_n_f64` forms. Important symbols are `vmla*`, `vmls*`, `vfmaq_n_f64`, and `vfmsq_n_f64`; generic multiply-add/subtract cases lower to `fmul` then `fadd`/`fsub`, scalar operands are expanded with `insertelement`, and lane/laneq forms use `shufflevector` replication. The fused double-precision cases lower to `llvm.fma.v2f64`, with `vfmsq_n_f64` implemented by negating one multiplicand first. Dependencies are `arm_neon.h`, AArch64/ARM targets, and `mem2reg,sroa`. Integration role: distinguishes ordinary ACLE multiply-accumulate APIs from explicitly fused ones and shows how frontend lane semantics are normalized before optimization. Risks/study notes: the file is valuable for studying when Clang emits generic arithmetic versus `llvm.fma`; tests assume no later fusion of the non-fused forms, so optimization-policy changes could affect expectations.
