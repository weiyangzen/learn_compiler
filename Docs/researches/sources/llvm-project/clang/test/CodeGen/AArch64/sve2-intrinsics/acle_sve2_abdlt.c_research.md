# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abdlt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abdlt.c`
- Purpose: Top-half counterpart for widening absolute-difference, checking `svabdlt*`.
- Important symbols/config: Same signed/unsigned and `_n_` matrix, but FileCheck expects `llvm.aarch64.sve.sabdlt/uabdlt.*`.
- Dependencies/integration/risks/study notes: Integration role is half-selection correctness for widening difference intrinsics. Study alongside `abdlb` to separate bottom/top semantics; risk is mostly maintenance duplication.
