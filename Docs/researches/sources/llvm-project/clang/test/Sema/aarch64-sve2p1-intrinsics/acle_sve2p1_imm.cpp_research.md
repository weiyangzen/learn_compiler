# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2p1-intrinsics/acle_sve2p1_imm.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p1-intrinsics/acle_sve2p1_imm.cpp`
Immediate-argument validator for new SVE2.1 intrinsics. It covers lane extraction (`svpext_lane*`), `svwhile*` and `svcntp` count-multiple semantics, 2-way `svdot_lane_*`, BF16 lane ops guarded by `+b16b16`, `svextq_*` offsets, `svpmov_lane_*`, tuple indexers `svset*/svget*`, `svdup_laneq_*`, and AES2 lane intrinsics. This file integrates multiple frontend validators: constant-integer enforcement, closed intervals, and “multiple of 2” constraints; risk is high surface area because one file pins many unrelated diagnostics.
