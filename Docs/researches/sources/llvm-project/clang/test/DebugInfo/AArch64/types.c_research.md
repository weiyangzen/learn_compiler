# Research: sources/llvm-project/clang/test/DebugInfo/AArch64/types.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/AArch64/types.c`
Purpose: checks that AArch64-specific `__mfp8` gets a proper typedef/basic-type debug description when `-fp8` is disabled. Key symbol is local `__mfp8 mfp8`; integration is target-specific builtin type registration into debug info. Study note: this is a narrow ABI/debug-typing regression.
