# Research: sources/llvm-project/clang/test/Sema/arm64-neon-args.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm64-neon-args.c`
Small AArch64 NEON semantic test. `vcopyq_laneq_f32` must take a constant lane index, while `vmlsq_lane_f32` is shown in a valid use. Integration is intrinsic argument-constness checking through `<arm_neon.h>`.
