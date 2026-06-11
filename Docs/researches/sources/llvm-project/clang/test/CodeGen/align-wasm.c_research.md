# Research: sources/llvm-project/clang/test/CodeGen/align-wasm.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/align-wasm.c`
Purpose: verifies Wasm stack/local alignment for a local `float[4]`. Important symbols/config: `test1_g`, external sink `test1_f`, and expected `alloca [4 x float], align 16` on wasm32 and wasm64; integration is target-specific preferred stack alignment for vector-like arrays. Risks/study notes: Wasm datalayout or stack model changes could silently alter local alignment.
