# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create2.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create2.c`
- Purpose: ABI-oriented test for tuple construction intrinsic `svcreate2_*`, covering integer, unsigned, FP, `mf8`, and `bf16` x2 tuples.
- Important symbols/config: `ATTR` becomes `__arm_streaming` under SME; `SVE_ACLE_FUNC` handles overloaded spelling; IR is plain aggregate construction with `insertvalue`, not a target intrinsic, which is the key ABI fact.
- Integration, dependencies, risks, study notes: depends on tuple typedefs from `<arm_sve.h>`; useful for binary-tooling study because it shows x2 tuples are represented as LLVM aggregates of two scalable vectors, with `mf8` materialized as `i8` lanes and `bf16` as `bfloat`.
