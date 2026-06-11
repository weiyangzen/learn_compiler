# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmul_lane.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmul_lane.c`
Purpose: tests `svmul_lane_bf16` lane-immediate lowering for BF16 vectors. Important symbols are only `SVE_ACLE_FUNC`; the three functions exercise legal lane constants `1`, `3`, and `7` and expect `llvm.aarch64.sve.fmul.lane.nxv8bf16`. Dependencies are `arm_sve.h` and `+sve2/+sve2p1/+sve-b16b16/+sve`; integration role is frontend validation that lane-based ACLE forms pick the dedicated lane intrinsic rather than a manual extract/splat sequence. Main risk is incorrect lane range enforcement or lowering to the wrong immediate. Study note: this is a very focused immediate-encoding regression test.
