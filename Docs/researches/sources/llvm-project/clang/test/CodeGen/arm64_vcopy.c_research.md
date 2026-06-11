# Research: sources/llvm-project/clang/test/CodeGen/arm64_vcopy.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64_vcopy.c`
Purpose: tests lane-to-lane vector copy intrinsics. Important symbols are `test_vcopyq_laneq_*` across integer and floating vector widths; each should lower to an `extractelement` from the source vector and `insertelement` into the destination vector. Dependency is `arm_neon.h`. Integration role: confirms frontend semantic lowering of `vcopyq_laneq_*` builtins without backend-specific pattern matching. Risk/study note: lane immediates are the entire point here, so off-by-one bugs show up cleanly.
