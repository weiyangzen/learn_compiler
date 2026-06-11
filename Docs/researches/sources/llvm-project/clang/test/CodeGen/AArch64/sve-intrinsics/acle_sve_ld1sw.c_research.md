# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sw.c

Source group: `group-005130-8482d5ae89a8`
Grouped report: `Docs/researches/groups/group-005130-8482d5ae89a8_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sw.c`
- Purpose: Tests `svld1sw*` lowering, i.e. signed 32-bit loads widened to 64-bit lanes, including scalar-base, `vnum`, gather-offset, gather-index, and base-vector variants.
- Important configuration: Same Clang/FileCheck harness pattern; overloaded and non-overloaded ACLE names are both verified, with C++ mangling checks included.
- Important symbols: `test_svld1sw_{s64,u64}`, `*_vnum_*`, and gather helpers for `_u64base`, `s64/u64 offset`, `s64/u64 index`, and base-plus-scalar index/offset forms.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv2i32` followed by `sext` to `nxv2i64`. Gather lowering uses only 64-bit base/index/offset forms (`nxv2i64` address vectors), plus scalar-index scaling via `shl i64 ..., 2` for 4-byte elements.
- Integration role: Covers the smallest family here, but it is the clearest example of 32-to-64 signed widening and of the address-scaling rules for word-sized indexed accesses.
- Risks: Unsigned destinations still sign-extend because the operation is “load signed word,” not “produce unsigned arithmetic.” Only 64-bit destination forms exist in the visible file, so anyone expecting 32-bit destinations would need other tests. SME mode again excludes the gather block.
- Study notes: Compare this file with `ld1uw`: the structure is nearly identical except for `sext` vs `zext`. The scalar-index `shl` by 2 is the key clue that index addressing scales by source element width.
