# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip1.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip1.c`
Purpose: general `svzip1` lowering coverage across integer, FP, `bfloat16`, and predicate `b8/b16/b32/b64` forms, with overloaded-name and SME streaming checks. It expects `llvm.aarch64.sve.zip1.*` or boolean-specific variants like `zip1.b32`.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and direct boolean builtin calls for predicate forms. Integration role is to verify the non-q zip frontend surface and predicate-specialized lowering. Risk: boolean and non-boolean zip paths use different intrinsic namespaces, so dispatch bugs could be type-specific.
