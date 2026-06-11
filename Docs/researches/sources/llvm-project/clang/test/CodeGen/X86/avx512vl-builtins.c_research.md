# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c/chunk-f43dbd3389d0-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c/chunk-f43dbd3389d0-00002-of-00003_research.md` |
| 3 | 524288-539111 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c/chunk-f43dbd3389d0-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f43dbd3389d0-00001-of-00003`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c`

**Purpose:** This is a Clang CodeGen regression test for AVX-512VL X86 builtins. It compiles as both C and C++ with AVX-512F and AVX-512VL enabled, emits LLVM IR, and uses `FileCheck` to verify that intrinsics lower to the expected IR operations or LLVM/X86 intrinsics.

**Test configuration:** The `RUN:` lines invoke `%clang_cc1` with `-ffreestanding`, `-flax-vector-conversions=none`, `-triple=x86_64-apple-darwin`, `-target-feature +avx512f`, `-target-feature +avx512vl`, `-Wall -Werror -Wsign-conversion`, and repeat coverage under `-fexperimental-new-constant-interpreter`. This makes the file both a codegen test and a constexpr-evaluation stress test for builtin wrappers.

**Important symbols and patterns:** The file defines many small `test_*` wrapper functions around AVX-512VL intrinsics from `<immintrin.h>`, mostly returning `__m128`, `__m256`, `__m128i`, `__m256i`, `__m128d`, `__m256d`, or `__mmask8`. The visible chunk covers integer compare-mask builtins, masked arithmetic, bitwise ops, floating compare predicates, FMA variants, blends, compress/expand operations, conversions, getexp/roundscale/scalef, min/max, abs, add/div/mul, and masked load/store-style compress/expand helpers.

**Dependencies:** It includes `<immintrin.h>` for Intel intrinsic declarations and `"builtin_test_helpers.h"` for `TEST_CONSTEXPR` and matcher helpers such as `match_v8si`, `match_m128`, `match_m256d`, `match_v4di`, and related vector comparison helpers. The checks depend on LLVM IR spellings such as `icmp`, `fcmp`, `select`, `shufflevector`, `sitofp`, `uitofp`, `fpext`, `llvm.fma.*`, `llvm.abs.*`, `llvm.smax/umax/smin/umin.*`, `llvm.masked.compressstore.*`, and X86-specific `llvm.x86.avx512.*` intrinsics.

**Integration role:** This file validates Clang’s builtin headers and CodeGen lowering for AVX-512VL forms, especially mask semantics. Masked builtins are expected to lower either to vector operations plus `select`, to mask `and` for predicate-producing operations, or to target-specific LLVM intrinsics where the backend needs special instruction semantics. The constexpr assertions also check that the header-level intrinsic definitions produce correct lane results during constant evaluation.

**Risks and sharp edges:** The checks are tightly coupled to LLVM IR shape, not just semantic behavior. Backend or middle-end canonicalization changes can break this test even if generated machine behavior remains valid. Mask lane widths are easy to get wrong: 128-bit double/int64 paths use 2 lanes, 128-bit float/int32 use 4, 256-bit double/int64 use 4, and 256-bit float/int32 use 8. The file also checks signed vs unsigned comparison and conversion distinctions, so confusing `s*`/`u*` predicates or `sitofp`/`uitofp` would be caught. The visible chunk ends mid-function at `test_m...`, so later coverage is unavailable here.

**Study notes:** The test is a useful map from Intel intrinsic names to expected LLVM IR lowering. `_mask_` forms generally preserve passthrough lanes, `_maskz_` forms zero inactive lanes, and predicate-mask forms usually combine compare results with the incoming mask via `and`. FMA negative variants are checked through `fneg` plus `llvm.fma`, while add-sub alternation uses X86 `vfmaddsub` intrinsics. Compress/expand memory forms use LLVM masked compressstore/expandload intrinsics, while register compress/expand uses X86 AVX-512 mask intrinsics.

### Chunk 2: `chunk-f43dbd3389d0-00002-of-00003`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c`

This chunk is a large middle slice of Clang's X86 CodeGen regression test for AVX-512VL intrinsics. It defines many small `test_*` wrapper functions that call Intel-style intrinsics and uses `// CHECK-LABEL:` / `// CHECK:` comments to assert the generated LLVM IR shape. It also includes many `TEST_CONSTEXPR(...)` assertions, so the file is testing both IR lowering and compile-time evaluability for selected builtin wrappers.

Important visible symbols are the `test_mm*` and `test_mm256*` functions. Covered intrinsic families include masked/zero-masked arithmetic (`sqrt`, `sub`, `scalef`), scatter/gather, `permutex`/`permutex2var`, signed and unsigned extension/narrowing conversions, rotates via `llvm.fshl`/`llvm.fshr`, logical/arithmetic shifts, aligned and unaligned masked loads/stores, moves, broadcasts, shuffles/unpacks, `rcp14`/`rsqrt14`, `fixupimm`, `getmant`, mask-test intrinsics, ternary logic, insert/extract lane operations, and `alignr`. Most functions validate 128-bit and 256-bit AVX-512VL forms, with masks represented as `__mmask8`.

The key configuration mechanism is FileCheck embedded in comments. The checks assert either target-specific LLVM intrinsics such as `@llvm.x86.avx512.mask.scalef.ps.256`, `@llvm.x86.avx512.pternlog.d.128`, `@llvm.x86.avx512.mask.pmovus.qw.256`, or generic IR constructs such as `select`, `shufflevector`, `trunc`, `sext`, `zext`, `load`, `store`, and `llvm.masked.load/store`. Some checks also verify alignment-sensitive behavior: aligned loads/stores use `align 16` or `align 32`, while unaligned forms use `align 1`.

Visible dependencies include Clang's X86 intrinsic headers for types and functions like `__m128`, `__m256i`, `_mm_maskz_*`, `_mm256_*`, plus test helper macros/functions such as `TEST_CONSTEXPR`, `match_m128`, `match_v4si`, `match_v8si`, `match_m256i`, etc. Those helpers are not defined in this chunk, so their implementation should not be assumed. The tests also depend on LLVM intrinsic naming and IR canonicalization remaining stable enough for FileCheck.

Integration-wise, this file sits in Clang's CodeGen test suite and acts as ABI/binary-tooling-relevant coverage for the frontend-to-LLVM lowering contract of AVX-512VL builtins. It verifies that masked forms preserve merge-vs-zero semantics through `select`, that immediate arguments produce expected shuffle masks or target intrinsics, and that memory forms lower to the intended masked load/store or gather/scatter intrinsic.

Risks are mostly test brittleness and coverage drift. These checks are sensitive to IR spelling, intrinsic names, vector lane order, poison/zeroinitializer choices, and alignment annotations. A notable visible typo is `// check:` lowercase in `test_mm_storeu_epi64`, which likely will not be consumed by a `CHECK` FileCheck prefix. Several functions use different immediate values in the wrapper call versus `TEST_CONSTEXPR` examples, so study them as separate checks rather than paired expectations.

Study notes: read this chunk by intrinsic family, not linearly. For each family, compare the unmasked, merge-masked, and zero-masked forms. The recurring pattern is: compute intrinsic result, build lane mask, then either select with passthrough operand or select with zero. The `TEST_CONSTEXPR` cases are especially useful for understanding lane order, mask-bit numbering, truncation/saturation behavior, and immediate shuffle encoding.

### Chunk 3: `chunk-f43dbd3389d0-00003-of-00003`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c`

Partial chunk of a Clang CodeGen test for AVX-512VL x86 intrinsic lowering. The visible code defines small wrapper functions around AVX-512VL intrinsics and uses `// CHECK:` comments for FileCheck expectations against generated LLVM IR.

Purpose: verify that Clang lowers selected masked AVX-512VL builtins to the expected LLVM IR operations, including `shufflevector`, `select`, `icmp`, `and`, `fpext`, and AVX-512 conversion intrinsics.

Important symbols and tested intrinsic families:
- Masked move/duplicate/shuffle:
  - `_mm256_mask_moveldup_ps`, `_mm256_maskz_moveldup_ps`
  - `_mm_mask_shuffle_epi32`, `_mm_maskz_shuffle_epi32`
  - `_mm256_mask_shuffle_epi32`, `_mm256_maskz_shuffle_epi32`
  - `_mm256_permutex2var_epi32`, `_mm256_mask_permutex2var_epi32`
- Masked vector moves:
  - `_mm_mask_mov_pd`, `_mm_maskz_mov_pd`
  - `_mm256_mask_mov_pd`, `_mm256_maskz_mov_pd`
  - `_mm_mask_mov_ps`, `_mm_maskz_mov_ps`
  - `_mm256_mask_mov_ps`, `_mm256_maskz_mov_ps`
- Half/float conversions:
  - `_mm_mask_cvtph_ps`, `_mm_maskz_cvtph_ps`
  - `_mm256_mask_cvtph_ps`, `_mm256_maskz_cvtph_ps`
  - `_mm_mask_cvtps_ph`, `_mm_maskz_cvtps_ph`
  - `_mm256_mask_cvtps_ph`, `_mm256_maskz_cvtps_ph`
  - rounded variants using `_MM_FROUND_TO_ZERO` and `_MM_FROUND_NO_EXC`
- Integer comparison mask intrinsics:
  - `_mm_cmpeq_epi32_mask`, `_mm_cmpeq_epi64_mask`
  - `_mm_cmpgt_epi32_mask`, `_mm_cmpgt_epi64_mask`
  - 256-bit and masked variants.

Configuration and test mechanics:
- `CHECK-LABEL` anchors each wrapper function.
- `CHECK` lines assert IR-level lowering patterns rather than final assembly.
- `TEST_CONSTEXPR(...)` checks compile-time constant evaluation behavior for several intrinsics.
- Helper match macros such as `match_m256`, `match_v4si`, `match_v8si`, `match_m128d`, `match_m256d`, and `match_m128` are referenced but not defined in this chunk.

Dependencies:
- Requires Clang’s x86 intrinsic headers and vector typedefs such as `__m128`, `__m256`, `__m128i`, `__m256i`, `__m128d`, `__m256d`, `__mmask8`, `__v4si`, `__v8si`, and `__v8sf`.
- Depends on LLVM FileCheck conventions.
- Depends on target features for AVX-512VL-related intrinsic availability, though the run lines and feature flags are outside this chunk.

Integration role:
- This file is part of Clang’s regression suite for x86 builtin CodeGen.
- It protects frontend intrinsic definitions and lowering from regressions, especially mask semantics:
  - masked forms select between computed result and passthrough operand;
  - maskz forms select between computed result and zero;
  - comparison mask forms lower to vector `icmp`, optionally combined with an input mask via `and`.

Risks and fragile areas:
- `CHECK` expectations are tightly coupled to LLVM IR shape. Legitimate optimization or canonicalization changes can break the test even if semantics remain correct.
- Shuffle masks are especially error-prone because lane-local behavior differs between 128-bit and 256-bit forms.
- Mask width must match the vector lane count; incorrect truncation or extension could silently affect semantics.
- Conversion tests rely on specific intrinsic names such as `@llvm.x86.avx512.mask.vcvtps2ph.128` and `.256`, making them sensitive to intrinsic renaming or lowering refactors.
- The constexpr checks help catch semantic errors in header-level constant evaluation, not just IR emission.

Study notes:
- For masked intrinsics, read each test as “compute vector result, then apply lane mask with `select`.”
- For `_mask_*`, inactive lanes come from passthrough `__W`.
- For `_maskz_*`, inactive lanes become zero.
- For compare-mask intrinsics, unmasked comparisons produce vector predicate masks; masked forms additionally `and` the predicate with the supplied mask.
- The visible chunk is only a partial view, so file-level run commands, includes, target attributes, and helper macro definitions are not available here.
