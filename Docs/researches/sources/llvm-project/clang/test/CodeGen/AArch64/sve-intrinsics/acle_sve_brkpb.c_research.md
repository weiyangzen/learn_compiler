# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_brkpb.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_brkpb.c`
- Purpose: regression for `svbrkpb_b_z`.
- Important symbols/config: same as `brkpa`; one wrapper, one expected intrinsic.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.brkpb.z.nxv16i1`.
- Integration role: ensures the `brkpb` builtin is wired to the correct LLVM predicate intrinsic in both C and C++ test modes.
- Risks: same limited breadth as `brkpa`; failures likely indicate builtin table or intrinsic name drift.
- Study notes: useful as a narrow opcode-selection test rather than a semantic masking test.
