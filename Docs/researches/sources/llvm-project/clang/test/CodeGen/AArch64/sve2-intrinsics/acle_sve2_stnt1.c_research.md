# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_stnt1.c`
- Purpose: Large store-lowering matrix for non-temporal scatter stores `svstnt1_*` across scalar-base vectors, pointer-base plus offset/index vectors, scalar offset/index variants, and data types `s/u/f`.
- Important symbols/config: Many forms require `svbool` narrowing via `convert.from.svbool`; pointer-based forms lower to `llvm.aarch64.sve.stnt1.scatter.*.p0`; scalar-base forms use `scatter.scalar.offset`; scalar index forms synthesize byte offsets with `shl` by element size (`2` for 32-bit, `3` for 64-bit).
- Dependencies: `arm_sve.h`, `+sve2`, LLVM scatter-store intrinsics, typed pointers/offset vectors, `FileCheck`.
- Integration role: Exercises ACLE name mangling across the richest addressing-mode surface in this subset and verifies Clang chooses the correct addressing intrinsic family.
- Risks: Very pattern-heavy and brittle to benign IR reshaping; only CodeGen shape is checked, not aliasing, alignment, or cache behavior implied by “non-temporal”.
- Study notes: Key distinction is among `_base`, `_offset`, `_index`, and scalar `offset/index` suffixes; the emitted IR shows when Clang scales an index vs passes an offset directly.
