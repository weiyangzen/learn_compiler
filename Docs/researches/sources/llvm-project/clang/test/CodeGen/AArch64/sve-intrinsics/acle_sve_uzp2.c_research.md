# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp2.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp2.c`
Purpose: general SVE `svuzp2` lowering tests across integer, FP, `bfloat16`, and predicate `b8/b16/b32/b64` forms. It mirrors `uzp1.c` but expects `llvm.aarch64.sve.uzp2*` intrinsics.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, overloaded/non-overloaded ACLE paths, and direct bool helper calls like `svuzp2_b64`. Integration role is family-completeness for unzip codegen and ACLE name resolution. Risk/study note: the close parallel with `uzp1.c` means maintenance errors are likely to be copy/paste related.
