# Research: sources/llvm-project/clang/test/CodeGen/X86/sse2-builtins-constrained-cmp.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse2-builtins-constrained-cmp.c`
- Purpose: strict-FP comparison coverage for SSE2 double-precision compare intrinsics.
- Key symbols/config: `_mm_cmpeq_pd`, `_mm_cmpge_pd`, `_mm_cmpgt_pd`, `_mm_cmple_pd`, `_mm_cmplt_pd`, `_mm_cmpneq_pd`, `_mm_cmpn*`, `_mm_cmpord_pd`, `_mm_cmpunord_pd`; run lines use `+sse2` and strict exception behavior on x86_64 and i386.
- Dependencies/integration: uses `<immintrin.h>`; checks `llvm.experimental.constrained.fcmp/fcmps.v2f64` followed by sign-extension to `<2 x i64>` masks.
- Risks/study notes: essentially the SSE file’s double-precision counterpart; useful for comparing mask representation and predicate choice across float widths.
