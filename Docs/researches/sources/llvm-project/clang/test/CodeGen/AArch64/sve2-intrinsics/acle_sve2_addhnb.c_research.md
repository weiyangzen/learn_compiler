# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addhnb.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addhnb.c`
- Purpose: Tests narrowing add-high bottom intrinsics `svaddhnb*`, which combine wide operands and return narrowed bottom-half results.
- Important symbols/config: Signed/unsigned `16->8`, `32->16`, `64->32` plus `_n_` scalar forms; FileCheck expects `llvm.aarch64.sve.addhnb.*`.
- Dependencies/integration/risks/study notes: Integration role is type-shape verification for narrowing operations. Study note: result vector doubles lane count as element width narrows. Risk is confusion with `addhnt`, which reuses an existing narrow destination vector.
