# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_loads.c

Source group: `group-005158-2f1cd344b52b`
Grouped report: `Docs/researches/groups/group-005158-2f1cd344b52b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_loads.c`
Purpose: Regression test for SVE2.1 `svld1q_gather*` load intrinsics, especially 128-bit gather forms with vector bases, scalar offsets, vector indices, scaled indices, and vector offsets.

Important symbols/configuration:
- Uses the same `SVE_ACLE_FUNC(...)` macro for overloaded/non-overloaded spellings.
- `RUN:` lines compile to LLVM IR and normalize it with `mem2reg`, `instcombine`, and `tailcallelim`.
- The file is organized by addressing mode: vector base + scalar offset, vector base alone, scalar base + vector index, vector base + scaled index, and scalar base + vector offset.

Dependencies and lowering:
- Depends on `<arm_sve.h>` and Clang’s AArch64 SVE2.1 builtin lowering.
- FileCheck expects `llvm.aarch64.sve.convert.from.svbool.nxv1i1` before all 128-bit gathers, reflecting the special predicate shape for quad gathers.
- Addressing-mode coverage includes:
  - `ld1q.gather.scalar.offset.*` for vector base plus scalar byte offset.
  - `ld1q.gather.index.*` for scalar base plus vector index.
  - `ld1q.gather.vector.offset.*` for scalar base plus vector byte-offset vector.
- Scaled-index helpers verify explicit frontend scaling via `shl` by element size (`1`, `2`, or `3`) before calling the scalar-offset intrinsic.

Integration role:
- Validates ACLE-to-LLVM mapping for the more complicated gather APIs, where type, predicate width, and addressing mode change the intrinsic family.
- Also acts as an ABI/codegen check for less common types such as `bfloat16` and `mfloat8`.

Risks/study notes:
- The file is valuable for studying Clang’s lowering strategy: some ACLE “index” APIs become explicit byte scaling in IR rather than distinct backend semantics.
- There is a visible typo in function names/comments like `test_svdl1q_gather_*`; the checked IR still targets `svld1q` intrinsics, so the source name typo is only cosmetic but could confuse future maintenance.
- As with the other tests, coverage is exact and broad but only for successful codegen; no negative tests verify rejected type/addressing combinations.
