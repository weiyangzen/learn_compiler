# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins-constrained.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins-constrained.c`
- Purpose: tests how AVX-512VL conversion intrinsics interact with strict vs unconstrained FP IR generation.
- Configuration: requires `x86-registered-target`; runs on Linux and MSVC-style targets, with and without `-ffp-exception-behavior=strict`. `FileCheck` prefixes distinguish shared structure (`COMMON`, `COMMONIR`) from `UNCONSTRAINED` vs `CONSTRAINED`.
- Important symbols: `_mm/_mm256_mask{,z}_cvtph_ps` are checked for generic IR sequences ending in either plain `fpext` or `llvm.experimental.constrained.fpext`. `_mm/_mm256_mask{,z}_cvtps_ph` and `_cvt_roundps_ph` forms are checked to call `@llvm.x86.avx512.mask.vcvtps2ph.{128,256}`.
- Dependencies: `<immintrin.h>` only.
- Integration role: this is a bridge test between Clang frontend FP-mode handling and x86 intrinsic lowering. It confirms half-to-float expansion honors strict FP via constrained IR, while float-to-half conversion stays on the target intrinsic path.
- Risks: only conversion lowering is covered; it does not validate runtime exceptions or rounding behavior beyond intrinsic selection. The tests depend on exact IR shape (`bitcast`, `shufflevector`, constrained call), so backend/frontend refactors may require coordinated updates.
- Study notes: the most important distinction is semantic: `cvtph_ps` is decomposed into generic IR plus optional constrained FP, while `cvtps_ph` remains a target intrinsic because of rounding-mode encoding and instruction-specific behavior.
