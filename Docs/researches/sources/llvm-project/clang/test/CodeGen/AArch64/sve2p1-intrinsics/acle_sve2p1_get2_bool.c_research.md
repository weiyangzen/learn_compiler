# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_get2_bool.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_get2_bool.c`
Purpose: tests extracting elements `0` and `1` from `svboolx2_t` via `svget2_b`. Important symbols are `ATTR` and `SVE_ACLE_FUNC`; IR reconstructs the tuple aggregate from coerced parameters and then uses `extractvalue`. Dependencies are `arm_sve.h` and the same SVE/SME test matrix used by create/get tuple tests; integration role is ABI-level verification of tuple argument lowering rather than instruction lowering. Risk is aggregate-member ordering and Clang’s internal coercion of tuple structs into multiple parameters. Study note: this file makes tuple ABI behavior explicit, because there is no target intrinsic hiding the lowering steps.
