# Research: sources/llvm-project/clang/test/DebugInfo/Generic/cfi-check-fail-debuginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/cfi-check-fail-debuginfo.c`
Purpose: validates CFI icall instrumentation with debug-info annotation, especially the artificial inlined frame for `__ubsan_check_cfi_icall`. Key symbols are `caller`, `llvm.type.test`, `__cfi_slowpath`, `!type` metadata, and the trap/debug locations. Integration spans CFI lowering, type metadata, and debug inline-at chains; risk is exact hash/type strings and optimizer-shaped IR.
