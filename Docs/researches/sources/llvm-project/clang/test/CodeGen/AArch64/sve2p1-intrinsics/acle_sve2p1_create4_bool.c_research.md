# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_create4_bool.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_create4_bool.c`
Purpose: same pattern as `create2_bool`, but for `svboolx4_t` via `svcreate4_b`. Important symbols are `ATTR` and `SVE_ACLE_FUNC`; IR is a four-field aggregate assembled through chained `insertvalue`. Dependencies and integration role are the same as the x2 variant, but this file specifically checks larger tuple ABI lowering. Risks: field ordering and frontend coercion of 4-element tuple returns; the parameter name `x4` is just a source identifier, but it highlights how easy it is to misread tuple member ordering. Study note: compare with `get4_bool` for the reverse direction and Clang’s tuple coercion behavior.
