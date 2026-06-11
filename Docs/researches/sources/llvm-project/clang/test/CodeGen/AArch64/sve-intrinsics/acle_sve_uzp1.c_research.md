# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp1.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp1.c`
Purpose: general SVE `svuzp1` codegen coverage, including integers, FP, `bfloat16`, and predicate-width-specific boolean forms `b8/b16/b32/b64`. It verifies plain `uzp1` lowering, overloaded naming, C/C++ mangling, and SME streaming compatibility.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and direct calls to specialized boolean entry points like `svuzp1_b16`. Integration role is broader than the `-fp64` variant because it also exercises predicate overload surface and type-specific LLVM intrinsic names (`uzp1.b16`, etc.). Risk: boolean forms use distinct intrinsic spellings from data-vector forms, so they are a likely regression point in builtin dispatch.
