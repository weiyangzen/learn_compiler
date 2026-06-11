# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create4.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create4.c`
- Purpose: analogous tuple ABI test for `svcreate4_*`, covering x4 tuple construction for integer, unsigned, FP, `mf8`, and `bf16`.
- Important symbols/config: uses `ATTR` and `SVE_ACLE_FUNC`; lowering is four `insertvalue` steps into a 4-member scalable-vector aggregate; parameter naming uses `x0/x1/x2/x4` rather than `x3`, but the IR proves names are irrelevant to ABI shape.
- Integration, dependencies, risks, study notes: this is directly relevant to binary tooling because x4 tuples return as `{ vec, vec, vec, vec }`; the visible risk is mostly human confusion from the fourth parameter name rather than codegen ambiguity.
