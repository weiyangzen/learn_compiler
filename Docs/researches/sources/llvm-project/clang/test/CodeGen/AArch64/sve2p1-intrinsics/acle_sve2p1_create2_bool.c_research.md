# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_create2_bool.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_create2_bool.c`
Purpose: validates construction of `svboolx2_t` from two `svbool_t` values using `svcreate2_b`. Important pieces are `MODE_ATTR`, `SVE_ACLE_FUNC`, and the IR shape: two `insertvalue` operations into a `{ <vscale x 16 x i1>, <vscale x 16 x i1> }` aggregate. Dependencies are `arm_sve.h` and mixed SVE/SME test matrices; integration role is ABI-lowering coverage for tuple-valued boolean aggregates rather than arithmetic builtins. Risk is mostly structural ABI regressions: wrong aggregate order, bad streaming attribute, or incorrect overloaded-name resolution. Study note: this pairs naturally with `get2_bool` to understand tuple create/extract lowering.
