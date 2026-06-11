# Research: sources/llvm-project/clang/test/CodeGen/X86/sse.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse.c`
- Purpose: focused regression tests for `_mm_slli_si128` / `_mm_srli_si128` lowering after mem2reg.
- Key symbols/config: `utils/update_cc_test_checks.py`-generated checks, `_mm_slli_si128`, `_mm_srli_si128`, shift counts `0`, `5`, `16`; run line uses `opt -passes=mem2reg`.
- Dependencies/integration: uses `<emmintrin.h>`; verifies byte-shift intrinsics become explicit `bitcast` + `shufflevector` patterns rather than opaque target intrinsics.
- Risks/study notes: comments note reversed byte order due to XMM layout; good file for understanding how byte-lane semantics appear in canonical LLVM IR.
