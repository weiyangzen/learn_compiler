# Research: sources/llvm-project/clang/test/CodeGen/arm-cmse-secure.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-secure.c`
Purpose: secure-mode companion to the previous file. Under `-mcmse`, the code expects all four primitives (`tt`, `ttt`, `tta`, `ttat`) and accesses a wider set of `cmse_address_info_t.flags`, including secure/nonsecure and IDAU/SAU fields. Integration role is secure-header lowering; risk is incomplete secure-mode builtin coverage.
