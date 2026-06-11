# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdcmlah.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdcmlah.c`
- Purpose: verifies signed saturating rounded doubling complex multiply-accumulate with rotation, `svqrdcmlah`.
- Important symbols/configuration: tests all legal rotations `0/90/180/270`; lane forms add both a lane index and a rotation immediate, exercising two immediate operands in one builtin.
- Dependencies/integration: checks lowering to `llvm.aarch64.sve.sqrdcmlah.x.*` and `.lane.x.*`; no predicates are involved, so the IR is a direct call with immediates embedded.
- Risks/study notes: valuable for immediate-encoding study because rotation legality is central here; invalid rotations or non-constant rotations are not tested.
