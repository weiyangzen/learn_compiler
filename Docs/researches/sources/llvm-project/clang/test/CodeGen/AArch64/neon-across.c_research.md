# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-across.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-across.c`
Purpose: targeted regression test for the across-lane floating reduction intrinsic `vmaxnmvq_f32`. The single important symbol is `test_vmaxnmvq_f32`, and the check asserts lowering to `@llvm.aarch64.neon.fmaxnmv.f32.v4f32` under `-target-feature +neon` after `mem2reg`. Dependencies are `arm_neon.h`, AArch64 target registration, and the specific AArch64 reduction intrinsic namespace. Integration role: validates that this ACLE reduction stays target-specific in IR, unlike simple lane-wise arithmetic that can lower to generic vector ops. Risk/study note: coverage is intentionally narrow, so it guards one intrinsic well but does not exercise related reductions or NaN-edge variants beyond the selected `maxnm` form.
