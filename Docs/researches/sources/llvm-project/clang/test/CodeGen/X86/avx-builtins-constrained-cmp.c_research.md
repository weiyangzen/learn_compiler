# Research: sources/llvm-project/clang/test/CodeGen/X86/avx-builtins-constrained-cmp.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx-builtins-constrained-cmp.c`
- Purpose/config: Large constrained-FP CodeGen test for AVX/SSE compare intrinsics under `-ffp-exception-behavior=maytrap` plus `#pragma float_control(except, on)`. It checks many `_mm*_cmp_*` forms on `__m256d`, `__m256`, `__m128d`, and `__m128`, mapping compare immediates to constrained `fcmp`/`fcmps` predicates or, for always-true/false forms, to legacy x86 compare intrinsics.
- Integration/risks/study notes: The core integration point is that exception behavior comes from AST/pragma metadata, not just the global command-line default, and that signaling vs non-signaling compares select `fcmps` vs `fcmp`. High-value study file for how x86 compare builtins bridge frontend floating-point semantics into LLVM constrained intrinsics; risk is sheer size and sensitivity to predicate naming or intrinsic selection changes.
