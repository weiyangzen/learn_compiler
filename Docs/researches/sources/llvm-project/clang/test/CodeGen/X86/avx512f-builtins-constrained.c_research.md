# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins-constrained.c

Source group: `group-005726-936a38807acf`
Grouped report: `Docs/researches/groups/group-005726-936a38807acf_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins-constrained.c`
- Purpose: strict-FP CodeGen test for AVX-512F builtins involving sqrt and half/float conversion paths, plus scalar masked sqrt forms.
- Configuration: `REQUIRES: x86-registered-target`; IR tested for Linux and MS-style modes, constrained and unconstrained FP modes, plus assembly checks. `STRICT` enables `#pragma float_control(except, on)` to ensure AST-derived strictness.
- Important symbols: `_mm512_sqrt_{pd,ps}` and masked/maskz variants; `_mm_mask{,z}_sqrt_{sd,ss}` scalar-lane forms; `_mm512_cvt_roundps_ph`, `_mm512_cvt_roundph_ps`, and `_mm512_cvtph_ps` families.
- Dependencies: `<immintrin.h>` only. Check prefixes separate generic IR expectations from constrained/unconstrained behavior.
- Integration role: verifies three lowering styles:
  - vector sqrt lowers to generic `llvm.sqrt.*` or constrained `llvm.experimental.constrained.sqrt.*`;
  - masked vector forms combine the computed result with original/zero lanes via predicate `select`;
  - half/float conversion intrinsics use AVX-512 target intrinsics for explicit-rounding forms, but generic `fpext` or constrained `fpext` for `_mm512_cvtph_ps`.
- Risks: the scalar masked sqrt checks are order-sensitive because they inspect element extraction, scalar operation, mask-bit extraction, select, and reinsertion. The file also guards cross-target frontend behavior by including Windows/MS compatibility runs.
- Study notes: the most revealing contrast is between `_mm512_cvtph_ps` and the explicit-rounding conversion intrinsics: one is modeled as generic half-to-float extension with optional constrained FP semantics, while the rounding-controlled ones map directly to AVX-512 conversion intrinsics.
