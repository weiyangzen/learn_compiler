# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_unpklo.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_unpklo.c`
Purpose: mirrors `unpkhi` for low-half unpack/widen operations via `svunpklo`. It checks lowering to `sunpklo`, `uunpklo`, and `punpklo` LLVM intrinsics, under plain and overloaded ACLE forms and under SVE/SME compile modes.
Important symbols/config: `MODE_ATTR` is present here, unlike `unpkhi`; `SVE_ACLE_FUNC` handles the overload switch. Integration role is coverage of the sibling low-half path and its predicate conversion helpers. Risk/study note: because high/low files are near-identical, they are easy to drift out of sync when new types or mode attributes are added.
