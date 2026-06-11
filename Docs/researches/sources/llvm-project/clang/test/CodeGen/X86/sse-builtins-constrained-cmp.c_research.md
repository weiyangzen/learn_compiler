# Research: sources/llvm-project/clang/test/CodeGen/X86/sse-builtins-constrained-cmp.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse-builtins-constrained-cmp.c`
- Purpose: verifies SSE compare wrappers emit constrained floating-point comparisons under strict exception behavior.
- Key symbols/config: `_mm_cmpeq_ps`, `_mm_cmpge_ps`, `_mm_cmpgt_ps`, `_mm_cmple_ps`, `_mm_cmplt_ps`, `_mm_cmpneq_ps`, `_mm_cmpn*`, `_mm_cmpord_ps`, `_mm_cmpunord_ps`; run lines use `-ffp-exception-behavior=strict`.
- Dependencies/integration: uses `<immintrin.h>`; checks `llvm.experimental.constrained.fcmp/fcmps` plus sign-extension and bitcast back to vector mask format.
- Risks/study notes: distinction between `fcmp` and `fcmps` predicates is intentional and tied to ordered/unordered semantics; this file is useful for tracing how classic SSE mask intrinsics interact with strict FP mode.
