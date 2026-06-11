# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c/chunk-edaa6710cc9a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c/chunk-edaa6710cc9a-00002-of-00003_research.md` |
| 3 | 524288-645431 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c/chunk-edaa6710cc9a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-edaa6710cc9a-00001-of-00003`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`

This chunk is the beginning of a Clang CodeGen regression test for AVX-512F intrinsic lowering. It compiles the same source as C and C++ for Darwin and Windows MSVC triples, with `+avx512f`, `-ffreestanding`, strict vector conversion settings, warnings as errors, and also repeats all runs with `-fexperimental-new-constant-interpreter`. Output is LLVM IR checked by `FileCheck`.

Important configuration and dependencies:
- Includes `<immintrin.h>` for AVX/SSE intrinsic declarations.
- Includes `"builtin_test_helpers.h"` for `TEST_CONSTEXPR` and vector matcher helpers such as `match_m512`, `match_m512d`, `match_v16si`, `match_v8di`, `match_m128`, and related helpers.
- Uses AVX-512 vector/mask types: `__m512`, `__m512d`, `__m512i`, `__mmask8`, `__mmask16`, plus SSE/AVX subvector types like `__m128`, `__m128d`, `__m128i`, `__m256d`, and `__m256i`.

The visible tests are small wrapper functions named `test_*` that call one intrinsic each and assert the expected LLVM IR pattern. Coverage includes:
- Floating-point math: sqrt, rsqrt14, add/sub/mul/div, scalar `ss`/`sd` forms, min/max, and rounded variants.
- FMA families: `fmadd`, `fmsub`, `fnmadd`, `fnmsub`, `fmaddsub`, `fmsubadd`, including mask, maskz, mask3, rounded, `ps`, and `pd` variants.
- Memory operations: aligned/unaligned loads and stores, masked loads/stores, expected alignments `1` vs `64`, and `llvm.masked.load/store`.
- Mask operations and blends: `knot`, mask comparisons, mask blends, mask/z masking via LLVM `select`.
- Integer arithmetic/logical operations: add/sub/mul, `mullo`, `mul_epi32`, `mul_epu32`, and/or/xor/andnot.
- Shuffles/extracts: unpack hi/lo, alignr, extract 128/256-bit lanes, movedup.
- Comparisons: integer signed/unsigned comparisons and floating `cmp_ps/pd_mask` predicates covering many `_CMP_*` constants.
- Conversions: sign/zero extension from 8/16/32-bit lanes to 32/64-bit lanes.
- Rotates/shifts: `rol`, `ror`, variable rotates, immediate shifts, and mask/maskz forms.
- Special/target-specific intrinsics: fixupimm, comi round, undefined vector constructors.

Integration role:
- This file validates Clang’s frontend intrinsic headers and CodeGen lowering, not runtime execution.
- `FileCheck` expectations confirm whether intrinsics lower to generic LLVM operations like `fadd`, `fsub`, `icmp`, `fcmp`, `shufflevector`, `select`, `sext`, `zext`, `llvm.fma`, `llvm.sqrt`, `llvm.fshl/fshr`, or to x86-specific LLVM intrinsics such as `llvm.x86.avx512.*`.
- `TEST_CONSTEXPR` cases additionally verify constant evaluation semantics for many builtins, including mask lane selection and edge cases such as shift counts equal to or greater than lane width.

Risks and maintenance notes:
- The test is intentionally brittle around LLVM IR spelling, intrinsic names, alignment metadata, and generated instruction forms; backend or IR canonicalization changes can require coordinated `CHECK` updates.
- Mask semantics are a major risk area: `__mmask8` vs `__mmask16`, lane count truncation, maskz zeroing, mask merge-source behavior, and mask3 fallback operands are all tested repeatedly.
- Some wrappers have unused parameters, likely tolerated because the file is focused on intrinsic lowering under `-Wall -Werror`; changes must avoid introducing new warnings.
- Immediate operands matter: rounding constants, comparison predicates, shift counts, and extract indices are part of the tested ABI-facing intrinsic contract.
- This is only chunk 1 of 3; later parts may continue the fixupimm and remaining AVX-512F builtin coverage, so conclusions should stay limited to the visible portion.

### Chunk 2: `chunk-edaa6710cc9a-00002-of-00003`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`

This chunk is a Clang CodeGen regression test for AVX-512F intrinsic lowering. It defines many small `test_*` wrapper functions that call Intel intrinsic APIs and pair them with `// CHECK` expectations for generated LLVM IR. The visible checks verify both direct lowering to `llvm.x86.avx512.*` intrinsics and generic IR forms such as `shufflevector`, `select`, `extractelement`, `insertelement`, `trunc`, `and`, `icmp`, and nontemporal loads/stores.

Important covered intrinsic families:

- Scalar/vector FP helpers: `fixupimm`, `getexp`, `getmant`, `roundscale`, `scalef`, `sqrt`, `rcp14`, `rsqrt14`.
- FP/int conversions: rounded and truncating `cvt*`/`cvtt*` between scalar/vector FP and signed/unsigned integers, including `#ifdef __x86_64__` 64-bit forms.
- Permute/shuffle/unpack/broadcast/insert/extract operations: many validate exact `shufflevector` lane maps.
- Masked operations: normal mask merge, maskz zeroing, and mask2/mask3 variants; checks commonly assert `select <N x i1>`.
- Gather/scatter builtins: `i32`/`i64` index forms for `ps`, `pd`, `epi32`, `epi64`.
- Shift operations: immediate, scalar-count, and per-lane variable shifts for 32/64-bit lanes, including edge counts.
- Ternary logic: `_mm512_ternarylogic_*` and masked/maskz variants with explicit truth-table immediates.
- Compress operations: masked and maskz compress for `pd`, `ps`, `epi64`, `epi32`.
- Narrowing/saturation/truncation conversions: signed/unsigned saturation and plain truncation from epi32/epi64 to smaller lanes, plus store forms.
- Mask register operations: `_mm512_kand`, `kandn`, `kor`, `kxnor`, `kxor`, `kunpackb`, `_knot_mask16`, `_kshiftli_mask16`, `_kshiftri_mask16`, `_cvtmask16_u32`, `_cvtu32_mask16`, `_load_mask16`, `_store_mask16`, and `kortest*`.
- Streaming memory operations: `_mm512_stream_*` and `_mm512_stream_load_si512`, checked for 64-byte alignment and `!nontemporal` metadata.

Dependencies are Clang’s x86 intrinsic headers, AVX-512 target support, LLVM intrinsic naming stability, and the surrounding test harness definitions not visible here, especially `TEST_CONSTEXPR`, `match_m512*`, `match_v16si`, `match_v8di`, etc. The `CHECK-LABEL`/`CHECK` comments imply this file is run through FileCheck against emitted LLVM IR.

Integration role: this file protects Clang builtin/header behavior and LLVM IR lowering for AVX-512F intrinsics. It tests API surface compatibility, constant-expression support for many header intrinsics, correct mask merge/zero semantics, immediate decoding, lane ordering, and architecture-gated 64-bit scalar conversion variants.

Risks and fragile points:

- Many tests depend on exact IR spelling and lane maps; legitimate CodeGen canonicalization changes can require updates.
- Some scalar masked operations intentionally check expanded generic IR instead of target intrinsics, so optimization or builtin implementation changes may disturb line-by-line `CHECK-NEXT` sequences.
- Immediate operands are central to correctness; wrong constants alter shuffle/permutation semantics silently.
- Mask width matters: `__mmask8` vs `__mmask16` must match lane count.
- The visible chunk is partial, so includes, run lines, target attributes, and helper macro definitions are not available here.

Study notes: read this as a catalog of expected AVX-512F intrinsic lowering patterns. For new or modified intrinsics, compare three layers: the C intrinsic call, the expected LLVM IR intrinsic or generic vector operation, and the constexpr lane/value test when present. Masked forms usually follow a predictable pattern: compute the unmasked result, convert mask bits to vector predicates, then `select` between computed value and passthrough or zero.

### Chunk 3: `chunk-edaa6710cc9a-00003-of-00003`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`

This chunk is a Clang CodeGen regression test for AVX-512F and related x86 intrinsic lowering. It defines many small `test_*` wrapper functions that call Intel-style intrinsics, then uses `// CHECK` directives to verify emitted LLVM IR patterns and `TEST_CONSTEXPR(...)` cases to verify constant-evaluation behavior for intrinsic macros/functions where supported.

Important covered intrinsic families include masked and maskz operations, expand/compress load/store, casts between `__m128`, `__m256`, `__m512`, integer and FP vector types, scalar conversions, set/setr/set1/setzero constructors, min/max, abs, roundscale/floor/ceil, gather/scatter, and `permutex2var`. The tests distinguish expected lowering styles: direct LLVM x86 intrinsics such as `@llvm.x86.avx512.mask.expand`, generic IR such as `fpext`, `sitofp`, `uitofp`, `bitcast`, `shufflevector`, `select`, `extractelement`, `insertelement`, and masked memory intrinsics such as `@llvm.masked.expandload`, `@llvm.masked.compressstore`, `@llvm.masked.load`, and `@llvm.masked.store`.

Key symbols and patterns:
- `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256i`, `__m128`, `__m128d`, `__m128i` are the central vector ABI types.
- `__mmask8` and `__mmask16` drive lane selection for merge-mask and zero-mask variants.
- `_MM_FROUND_*` constants are used to verify rounding-mode intrinsic lowering.
- `TEST_CONSTEXPR` plus match helpers such as `match_m512`, `match_m512d`, `match_m512i`, `match_v16si`, `match_v8di`, `match_v64qi`, etc. validate compile-time element results.
- `#ifdef __x86_64__` gates 64-bit scalar conversion intrinsics, matching ABI availability.

Dependencies visible in the chunk are Clang’s x86 intrinsic headers/types, LLVM FileCheck syntax, LLVM IR intrinsic names, and local test helper macros/types defined earlier in the same file. The chunk relies heavily on exact IR shape, including `poison`, `freeze`, `zeroinitializer`, vector masks produced via bitcasts, and lane-ordering through `shufflevector`.

Integration role: this file sits in Clang’s X86 CodeGen test suite and protects the frontend’s builtin/intrinsic mapping. It checks both semantic element results for constant expressions and the IR contract that later LLVM optimization/codegen stages consume. The tests are ABI-relevant because they exercise vector casts, scalar/vector conversion behavior, mask widths, lane ordering, and unaligned masked memory operations.

Risks and maintenance notes:
- FileCheck expectations are brittle when LLVM IR canonicalization changes, especially around `freeze poison`, `shufflevector`, `select`, and temporary bitcasts.
- Mask tests depend on precise lane numbering; changes to intrinsic definitions or helper macros can silently invert expected behavior if not covered by `TEST_CONSTEXPR`.
- Some checks validate generic IR rather than x86-specific intrinsics, so backend changes may not be relevant while frontend lowering changes are.
- The visible chunk starts mid-test, so earlier run lines, includes, target attributes, helper definitions, and full file context are not available here.

Study notes: focus on the recurring intrinsic triads: unmasked, `_mask_` merge, and `_maskz_` zeroing. For most operations, masked lowering is “compute full vector, then `select` with old value or zero.” Conversion tests are useful examples of when Clang emits generic IR (`sitofp`, `uitofp`, `fpext`) versus target intrinsics. Constructor tests document AVX-512 lane order: `_set_*` arguments are reversed into lane 0..N, while `_setr_*` preserves source order.
