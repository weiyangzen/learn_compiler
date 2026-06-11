# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addwb.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addwb.c`
- Purpose: Covers widening add-to-wide accumulator using bottom-half narrow inputs, `svaddwb*`.
- Important symbols/config: Signed/unsigned `saddwb/uaddwb` across `8->16`, `16->32`, `32->64`; `_n_` forms splat the narrow second operand.
- Dependencies/integration/risks/study notes: Integration role is mixed-width two-operand lowering where result width matches the accumulator. Study note: unlike `addlb`, the first operand is already widened. Risk is confusion with `addwt`, which selects the top half.
