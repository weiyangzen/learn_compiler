# Research: sources/llvm-project/clang/test/CodeGen/sanitize-metadata.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-metadata.c`
Purpose: baseline test for experimental sanitize metadata emission on atomic operations and function coverage. Important symbols are globals `x`/`y`, functions `empty` and `atomics`, `!pcsections` metadata, and module ctor/dtor functions for `sanmd_atomics2` and `sanmd_covered2`. Dependencies are x86_64/aarch64 codegen with `-fexperimental-sanitize-metadata=atomics`; integration role is to ensure atomic ops get op-level metadata and covered functions get function-level metadata plus registration hooks. Risk/study notes: the negative check on `empty` matters because metadata should only appear on covered entities, not every function.
