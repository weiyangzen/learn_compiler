# Research: sources/llvm-project/clang/test/CodeGen/arm-cmse-attr.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-attr.c`
Purpose: checks CMSE security attributes on function pointers and entry functions, with and without `-mcmse`. Important symbols are `cmse_nonsecure_call` on callback typedefs and `cmse_nonsecure_entry` on `f3`/`f4`; when enabled, these become function/call-site IR attributes, and when disabled they should not appear. Integration is with attribute parsing and secure-firmware codegen; risk is silent attribute dropping or leaking CMSE attrs into non-CMSE builds.
