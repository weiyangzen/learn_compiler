# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_whilelt.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_whilelt.c`
Purpose: companion test for strict-less-than predicate generation via `svwhilelt_*`. It covers the same signed/unsigned and `b8/b16/b32/b64` matrix as `whilele.c`.
Important symbols/config: unsigned calls map to `whilelo`, signed calls to `whilelt`; `MODE_ATTR` and `SVE_ACLE_FUNC` drive mode and name resolution. Integration role is to pin the compare-flavor split and predicate-width normalization to `svbool_t`. Risk/study note: these while-tests are sensitive to both intrinsic name selection and predicate vector width in IR, so they catch frontend dispatch bugs more than optimizer issues.
