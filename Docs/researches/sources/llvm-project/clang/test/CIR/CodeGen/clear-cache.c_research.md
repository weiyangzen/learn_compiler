# Research: sources/llvm-project/clang/test/CIR/CodeGen/clear-cache.c

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/clear-cache.c`
Purpose: verifies lowering of `__builtin___clear_cache` from C source to CIR `cir.clear_cache` and to LLVM `@llvm.clear_cache.p0`. Important symbols/configuration are the global `buffer[32]`, pointer decay plus `cir.ptr_stride` in CIR, and the x86_64 triple used for stable IR expectations. Dependencies/integration: CIR and OGCG are both expected to converge on the same LLVM intrinsic call, while target-specific backend expansion is explicitly left to LLVM tests elsewhere. Risks/study notes: ABI relevance is in pointer/address computation, not backend emission; any frontend change that alters decay/bitcast/stride patterns or intrinsic selection will surface here.
