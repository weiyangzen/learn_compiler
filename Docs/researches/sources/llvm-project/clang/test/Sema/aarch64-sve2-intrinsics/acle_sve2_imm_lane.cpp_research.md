# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_lane.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_lane.cpp`
Immediate-range validator for lane-indexed SVE2 intrinsics with both overloaded and non-overloaded ACLE spellings. The three functions group checks by legal ranges `[0,7]`, `[0,3]`, and `[0,1]` across multiply-accumulate, dot/complex ops, qdml* families, and LUTI intrinsics, using `svundef_*` and `svcreate2_*` to form minimal operands. It integrates with frontend constant-evaluation for lane operands; risk is broad diagnostic coupling because many intrinsic families share the same matcher logic.
