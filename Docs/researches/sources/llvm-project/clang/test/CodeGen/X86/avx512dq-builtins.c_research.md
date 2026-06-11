# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512dq-builtins.c

Source group: `group-005726-936a38807acf`
Grouped report: `Docs/researches/groups/group-005726-936a38807acf_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512dq-builtins.c`
- Purpose: broad AVX-512DQ builtin coverage test spanning mask logic, mask tests, arithmetic/bitwise operations, conversion families, range/reduce/fpclass intrinsics, and lane extract/insert/broadcast helpers, with heavy constexpr validation.
- Configuration: `RUN:` matrix covers C/C++, `x86_64` and `i386`, and repeats under `-fexperimental-new-constant-interpreter`. Uses `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`.
- Important symbols: several clusters:
  - Mask operations: `_knot_mask8`, `_kand*`, `_kor*`, `_kxor*`, `_kxnor*`, `_kortest*`, `_ktest*`, `_kadd*`, shifts, load/store, mask conversion helpers.
  - Vector ops: `_mm512_mullo_epi64`, bitwise `xor/or/and/andnot` on `ps/pd`.
  - Conversion ops: many `cvt*` / `cvtt*` signed and unsigned 64-bit conversions to/from `ps/pd`.
  - Miscellaneous AVX-512DQ features: `range*`, `reduce*`, `fpclass*`, mov-mask/movm, broadcast/extract/insert families.
- Dependencies: `<immintrin.h>` and `"builtin_test_helpers.h"`. The helper header is used extensively via `TEST_CONSTEXPR` and vector matcher macros.
- Integration role: this is a major header-to-IR conformance file. It checks whether Clang emits generic IR (`and`, `or`, `xor`, `mul`, `shufflevector`, `select`) where appropriate, and target intrinsics (`@llvm.x86.avx512.*`) where AVX-512-specific semantics are required.
- Risks: very broad scope means failures are not localized by feature family; many checks depend on exact shuffle masks and bitcast-to-`<N x i1>` representations of `__mmask*`, so small IR canonicalization changes can cause churn. The constexpr coverage also makes header implementation details observable.
- Study notes: the file is especially useful for understanding which AVX-512 intrinsics are “real” LLVM target intrinsics versus simple header expansions into generic IR. The mask sections also document Clang’s internal model of `__mmask8/__mmask16` as scalar integers bitcast to predicate vectors.
