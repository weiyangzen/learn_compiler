# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3_qshrn.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3_qshrn.cpp`
Negative feature-gating companion to the previous file for SVE2.3 qshrn-family intrinsics. `test(...)` covers the same narrowing families and uses overloaded/non-overloaded name selection to ensure both APIs emit the correct missing-feature diagnostics. It depends on `<arm_sve.h>` and target-feature checks, and serves as the semantic gate before immediate-range tests in `acle_sve2p3_imm.cpp`.
