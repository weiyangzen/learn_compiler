# Research: sources/llvm-project/clang/test/CodeGen/X86/sse2-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse2-builtins.c`
- Purpose: very large SSE2 conformance suite covering integer/vector arithmetic, saturating ops, comparisons, conversions, shuffles, shifts, loads/stores, fences, streaming ops, and constexpr evaluation.
- Key symbols/config: hundreds of `_mm_*` APIs over `__m128i`, `__m128d`, `__m128`; target matrix covers x86/x86_64, MS compatibility, signed-char variants, and experimental constant interpreter; helper macros from `builtin_test_helpers.h`.
- Dependencies/integration: depends on `<immintrin.h>` plus helper matchers; checks both generic IR idioms and many x86 intrinsics (`llvm.x86.sse2.*`, saturation intrinsics, pcmp/pack/shift ops, nontemporal stores).
- Risks/study notes: high-value study file for immediate-vs-variable shifts, signed vs unsigned saturation lowering, scalar-lane preservation, and constexpr header semantics. Risk hotspots include architecture-specific 64-bit-only APIs and exact element ordering in cast/shuffle helpers.
