# Research: sources/llvm-project/clang/test/CodeGen/X86/sse2-builtins-constrained.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse2-builtins-constrained.c`
- Purpose: strict-FP lowering checks for SSE2 sqrt intrinsics.
- Key symbols/config: `STRICT`, `_mm_sqrt_pd`, `_mm_sqrt_sd`, `#pragma float_control(except, on)`; run lines compare unconstrained vs constrained IR and assembly.
- Dependencies/integration: uses `<immintrin.h>`; validates `llvm.experimental.constrained.sqrt` emission and lane-preserving scalar reconstruction.
- Risks/study notes: same integration theme as SSE constrained sqrt, but on `<2 x double>` / scalar `double`, making it a clean reference for strict FP with SSE2 headers.
