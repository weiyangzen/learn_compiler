# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_whilele.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_whilele.c`
Purpose: tests `svwhilele_*` predicate-generation builtins for signed/unsigned 32-bit and 64-bit scalar bounds, and for all predicate granularities `b8/b16/b32/b64`. It verifies both direct-width predicates and conversions back to full `svbool_t`.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and the fact that unsigned variants lower to `whilels` intrinsics while signed variants use `whilele`. Integration role is critical for frontend selection of signed vs unsigned intrinsic families and for predicate-width conversion helpers. Risk: exact conversion sequences (`convert.to.svbool`) are asserted, so legalization changes may require broad updates.
