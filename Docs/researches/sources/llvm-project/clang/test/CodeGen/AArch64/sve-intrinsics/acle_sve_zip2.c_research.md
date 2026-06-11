# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip2.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip2.c`
Purpose: general SVE `svzip2` codegen test, covering integer, FP, `bfloat16`, and predicate-width variants plus overloaded forms and SME streaming mode. It checks lowering to `llvm.aarch64.sve.zip2.*` or boolean-specific `zip2.b*`.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and dedicated bool helper entry points. Integration role is the second-half sibling of `zip1.c`, keeping the interleave family fully covered. Risk: repetitive matrix-style coverage makes omissions easy if new element types are introduced elsewhere.
