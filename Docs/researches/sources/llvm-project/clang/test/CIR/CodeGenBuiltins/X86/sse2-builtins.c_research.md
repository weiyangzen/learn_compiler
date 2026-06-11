# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse2-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse2-builtins.c`
- Purpose: SSE2 builtin coverage for undefined vectors, element extract, cache/fence ops, shuffles, and unsigned 32-bit multiplication in 64-bit lanes.
- Key symbols/config: requires `+sse2`; includes `_mm_extract_epi16`, `_mm_clflush`, `_mm_lfence`, `_mm_mfence`, `_mm_pause`, shuffle builtins, and `_mm_mul_epu32`. Checks rely on `extractelement`, `shufflevector`, fence intrinsics, and mask-and-multiply logic after bitcasting to `<2 x i64>`.
- Integration/risk/study notes: `_mm_mul_epu32` is the key study case because it is expanded rather than mapped to a single x86 intrinsic: bitcast, mask low 32 bits, then multiply 64-bit lanes. `_mm_extract_epi16` also documents that no pextrw-specific lowering is expected at this stage.
