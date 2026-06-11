# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlfp16-builtins.c

Source group: `group-005731-decad369b076`
Grouped report: `Docs/researches/groups/group-005731-decad369b076_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlfp16-builtins.c`
- Purpose: large regression suite for AVX512VL+AVX512FP16 builtins covering construction/extraction, arithmetic, min/max, comparisons, reductions, reciprocal/sqrt/classification, integer/float conversion families, FMA families, complex-half operations, blends, and permutations.
- Configuration: C/C++ on `x86_64` and `i386` with `-flax-vector-conversions=none`, plus duplicated runs under `-fexperimental-new-constant-interpreter`; this file mixes IR-shape checks with extensive `TEST_CONSTEXPR` semantic checks.
- Important symbols: half-vector types `__m128h/__m256h/__m512h`, scalar `_Float16`, `_Float16 _Complex`; intrinsic families include `_mm[_256]_{add,sub,mul,div,min,max,abs,conj}_ph`, exhaustive `_mm[_256]_cmp_ph_mask` predicate mappings, `_mm[_256]_{rcp,rsqrt,getmant,getexp,scalef,roundscale,reduce,sqrt}_ph`, huge `cvt*`/`cvtt*` signed and unsigned conversions, `_mm[_256]_*fm*_*ph`, `_mm[_256]_*{fcmul,fcmadd,fmul,fmadd}_pch`, `_mm*_mask_blend_ph`, and `_mm[_256]_permutex*var_ph`.
- Dependencies: `immintrin.h` plus `"builtin_test_helpers.h"` for `match_*` helpers and constexpr assertions; the file relies heavily on literal vector initializers to pin down semantics.
- Integration role: this is the main frontend/codegen conformance surface for AVX512FP16 header support, checking both generic LLVM lowering (`fadd`, `fsub`, `fma`, `fcmp`, `vector.reduce`) and target-specific intrinsics under `llvm.x86.avx512fp16.*`.
- Risks/study notes: mask handling is subtle because some complex-half operations reinterpret packed half pairs as `float` lanes and then remap masks with truncation/shuffles; signed-zero behavior for `min/max` is explicitly tested and worth studying because it is easy to regress; compare-predicate coverage is unusually complete and serves as a direct map from Intel `_CMP_*` constants to LLVM `fcmp` predicates; alias intrinsics near the end confirm that multiple API spellings collapse to the same backend entry points.
