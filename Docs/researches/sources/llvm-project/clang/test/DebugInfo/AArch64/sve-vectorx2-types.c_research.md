# Research: sources/llvm-project/clang/test/DebugInfo/AArch64/sve-vectorx2-types.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/AArch64/sve-vectorx2-types.c`
Purpose: same debug-info verification for tuple-like SVE x2 vector types (`__clang_sv* x2_t`). Important symbols are the local x2 variables and expected scalable subrange multipliers; integration is Clang’s AArch64 debug type builder. Risk: tuple arity changes affect upper-bound expressions, so the explicit constants are the regression target.
