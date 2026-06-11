# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_dot.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_dot.c`
Purpose: tests x2 dot-product intrinsics for signed, unsigned, and floating-point forms, including lane variants. Important symbols are `ATTR` and `SVE_ACLE_FUNC`; IR checks target `sdot.x2`, `udot.x2`, `fdot.x2` and their `.lane.x2` counterparts with lane immediate `3`. Dependencies are `arm_sve.h`, SVE2.1 or SME2, and overloaded/non-overloaded C/C++ paths; integration role is ensuring new x2 dot-product ACLE surface maps to the correct element-type-specific LLVM intrinsics. Risks are type confusion between signed/unsigned/fp families and incorrect lane lowering. Study note: good reference for how Clang distinguishes same-shape ops purely by source element types.
