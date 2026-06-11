# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cdot.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cdot.c`
Purpose: covers complex dot-product intrinsics `svcdot` and lane forms for 8-bit-to-32-bit and 16-bit-to-64-bit accumulations. Important symbols/configuration: tests all four quarter-turn rotations (`0/90/180/270`) and lane-indexed forms (`svcdot_lane_*`), so immediate operands are central to the checks. Dependencies/integration: lowers to `llvm.aarch64.sve.cdot.*` and `llvm.aarch64.sve.cdot.lane.*`; note the mixed-type signatures where accumulator width differs from multiplicand width. Risks/study notes: this file is useful for studying how ACLE encodes both lane selection and rotation into LLVM immediate operands; mistakes here would likely surface as wrong intrinsic variant or swapped immediate order.
