# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1.c`
- Purpose: Broad load coverage for `svld1`, `svld1_vnum`, and many gather-load forms, across scalar types, bf16/mf8, and multiple addressing modes.
- Important symbols/config: `MODE_ATTR`, overloaded/non-overloaded macro, `#ifndef __ARM_FEATURE_SME` gating for the large gather section, and RUN lines using `instcombine` in addition to `mem2reg`/`tailcallelim`.
- Dependencies: `<arm_sve.h>`; masked loads via `llvm.masked.load.*`; predicate conversion via `convert.from.svbool.*`; scalable-vector addressing via `llvm.vscale.i64`; gather families including `ld1.gather.scalar.offset`, `ld1.gather.sxtw`, `ld1.gather.uxtw`, and `ld1.gather.*index`.
- Integration role: This is a key frontend-to-LLVM lowering matrix for SVE loads:
  - Plain `svld1_*` lowers to masked loads with zero inactive lanes.
  - `svld1_vnum_*` computes scalable byte offsets using `vscale * 16`.
  - Gather variants cover scalar bases stored in vectors, scalar base plus vector offsets/indices, signed vs unsigned extension, and scalar extra offset/index forms.
- Risks: High maintenance cost and high brittleness because checks encode detailed address arithmetic, exact intrinsic family selection, and SME-specific exclusion of gather tests.
- Study notes: This file is the richest source here for understanding how ACLE addressing-mode suffixes map into distinct LLVM intrinsic families and offset-scaling logic.
