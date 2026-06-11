# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-amo-header.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-amo-header.c`
This file validates header-level `<amo.h>` wrappers against PPC atomic-memory-operation intrinsics on pwr9. The important symbols are the `amo_lwat_*`, `amo_ldat_*`, `amo_stwat_*`, and `amo_stdat_*` families, each checked for the right intrinsic and selector integer for add/xor/or/and/max/min/swap, signed and unsigned, 32- and 64-bit. Its integration role is binding C header APIs to backend intrinsics; selector mismatches are the main risk.
