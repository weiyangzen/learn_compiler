# Research: sources/llvm-project/clang/test/Sema/bitint-bitfield-promote.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bitint-bitfield-promote.c`
Purpose: C23 `_BitInt` bit-field promotion test motivated by GH87641. Struct `S` covers various signed/unsigned precisions and widths; struct `T` asserts width cannot exceed `_BitInt` precision; `_Generic` static assertions verify unary `+` preserves the bit-precise type rather than promoting to `int`. Integration role: preserves new C23 typing rules in expression semantics.
