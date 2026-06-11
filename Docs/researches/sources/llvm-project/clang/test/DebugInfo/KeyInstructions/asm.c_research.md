# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/asm.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/asm.c`
Purpose: checks inline-asm call/result-store pairs are annotated as distinct key instruction atoms on AArch64 LS64. Important symbols are `load`, `load2`, inline asm `"ld64b $0,[$1]"`, and the `keyInstructions: true` subprogram flag. Integration is key-instruction support for inline asm plus `!srcloc`; risk is backend-dependent IR formatting.
