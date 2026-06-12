# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_x86.h

## Purpose

This header provides the x86-specific backend for libstdc++'s experimental SIMD layer. It specializes generic SIMD and mask operations for SSE, AVX, and AVX-512 targets, choosing the best intrinsic sequence available while preserving a constexpr-capable fallback path. In practice, it is the main bridge between higher-level `simd`/`simd_mask` abstractions and concrete x86 vector instructions.

## Important APIs and data structures

- Helper conversion and predicate utilities at the top of the file:
  - `__to_masktype` converts value vectors into integer mask-shaped vectors.
  - `__interleave128_lo`, `__xzyw`, `__movemask`, `__testz`, `__testc`, and `__testnzc` provide reusable shuffle and mask-test primitives.
  - `__maskload_*` wrappers abstract 128-bit vs 256-bit masked loads.
- ISA detection helpers:
  - `__is_sse_ps/pd`, `__is_avx_ps/pd`, and `__is_avx512_ps/pd` classify vector width and element type so later code can select exact intrinsic families.
- `_CommonImplX86`:
  - Extends `_CommonImplBuiltin`.
  - Supplies x86-optimized common helpers such as `_S_store`, `_S_store_bool_array`, and `_S_blend`.
  - Encapsulates AVX-512 mask blending and SSE4.1 blend fallbacks.
- `_SimdImplX86<_Abi, ...>`:
  - Extends `_SimdImplBuiltin<_Abi>`.
  - Implements SIMD value operations: masked load/store, multiplication, division/modulus workarounds, shift optimizations, comparisons, classification predicates, rounding/math, and masked unary updates.
  - Central type aliases include `_MaskMember`, `_S_full_size`, `_S_size`, and `_S_max_store_size`.
- `_MaskImplX86Mixin`:
  - Converts between mask bitsets, boolean vectors, and integer mask vectors.
  - Key entry points are `_S_to_maskvector` overloads and `_S_to_bits`.
  - Contains many width-conversion fast paths for SSE/AVX/AVX-512 mask materialization.
- `_MaskImplX86<_Abi, ...>`:
  - Extends `_MaskImplBuiltin<_Abi>`.
  - Implements mask load/store, bitwise/logical ops, masked assignment, quantifiers (`_S_all_of`, `_S_any_of`, `_S_none_of`, `_S_some_of`), popcount, and first/last-set queries.

## Control flow

- File entry is gated by `__cplusplus >= 201703L` and `_GLIBCXX_SIMD_X86INTRIN`; non-x86 or non-intrinsic builds fail early.
- Most functions follow the same dispatch pattern:
  - First handle `__builtin_is_constant_evaluated()` and sometimes constant-propagated vectors.
  - Then select the best ISA-specific intrinsic path with `if constexpr`.
  - Fall back to builtin/generic implementations if the target ISA lacks a direct instruction.
- `_SimdImplX86` is organized by operation family:
  - memory operations (`_S_masked_load`, `_S_masked_store*`)
  - arithmetic (`_S_multiplies`, `_S_divides`, `_S_modulus`)
  - bit shifts with extensive per-element-width specialization
  - comparisons and floating-point classification
  - math/rounding helpers
  - masked unary update optimization
- `_MaskImplX86Mixin` and `_MaskImplX86` form a parallel control path for mask values:
  - represent masks either as AVX-512 native bitmasks or legacy integer/vector masks
  - convert between bitmask and vector forms as needed by load/store and compare operations
  - use specialized horizontal queries for `all_of`/`any_of`/`popcount`

## Dependencies

- Internal libstdc++ SIMD infrastructure:
  - `_SimdWrapper`, `_SimdImplBuiltin`, `_MaskImplBuiltin`, `_CommonImplBuiltin`
  - `_VectorTraits`, `simd_abi::*`, `_BitMask`, `_SanitizedBitMask`
  - helper utilities such as `__vector_bitcast`, `__to_intrin`, `__intrin_bitcast`, `__lo128`, `__hi128`, `__concat`, `__and`, `__andnot`, `__or`
- x86 compiler intrinsics and builtins:
  - SSE/SSE2/SSE4.1, AVX/AVX2, AVX-512F/BW/DQ/VL, BMI2, POPCNT
  - many `__builtin_ia32_*` entry points and `_mm*`/`_mm256*`/`_mm512*` intrinsics
- Conditional compatibility hooks:
  - `_GLIBCXX_CLANG` alternate mask conversion helper `__movm`
  - `_GLIBCXX_SIMD_WORKAROUND_PR85048` and `_GLIBCXX_SIMD_WORKAROUND_PR90993`
  - optional include of `simd_x86_conversions.h`

## Integration points

- This header is not standalone application code; it is a low-level backend used by the experimental `std::simd` implementation in libstdc++.
- `_SimdImplX86` plugs into ABI-specific SIMD traits and is selected when the ABI corresponds to x86 vector targets.
- `_MaskImplX86` integrates with mask-centric algorithms, compare results, masked loads/stores, and boolean reductions used throughout the SIMD library.
- The helper conversions between native AVX-512 bitmasks and legacy vector masks are critical for interoperability between newer mask-register code paths and older SSE/AVX vector representations.

## Risks

- ISA complexity risk:
  - The file contains many finely split `if constexpr` branches keyed on element size, vector width, signedness, ABI flavor, and ISA feature macros. Small edits can easily break only one width/ISA combination.
- Semantic drift risk:
  - Several operations intentionally diverge from naive code generation to avoid poor compiler output, especially byte multiplies, integer division/modulus workarounds, and variable-width shifts.
- Mask representation risk:
  - AVX-512 paths use compact bitmasks while SSE/AVX paths often use full vector masks. Bugs at conversion boundaries (`_S_to_maskvector`, `_S_to_bits`, `_S_blend`) would be subtle and cross-cutting.
- Portability/compiler risk:
  - There are explicit GCC/Clang divergences and bug workarounds. Refactoring without validating both compiler families can regress codegen or correctness.
- Undefined-behavior sensitivity:
  - Shift code explicitly reasons about C++17 vs later rules and signed/unsigned edge cases. These sections are maintenance-sensitive.
- Floating-point classification risk:
  - `__FINITE_MATH_ONLY__` and AVX-512 FP-class intrinsics alter behavior depending on build flags and ISA support, so test expectations can differ by configuration.

## Test/build signals

- Build gating is explicit:
  - requires C++17 or newer
  - requires x86 SIMD intrinsic availability
  - behavior changes materially with SSE4.1, AVX, AVX2, AVX-512F/BW/DQ/VL, BMI2, and POPCNT
- Correctness signals inside the file:
  - frequent `static_assert` contracts
  - `__assert_unreachable` on supposedly impossible type/ISA combinations
  - constexpr fallbacks provide an alternate execution path that should remain behaviorally aligned with runtime intrinsics
- Maintenance/testing implications:
  - this file needs matrix coverage across multiple ISAs, element widths, signed/unsigned integer types, floating-point types, and partial/full vector sizes
  - particularly fragile areas are mask conversion, masked load/store, compare predicates, shifts, and nontrivial arithmetic workarounds
- There are no direct tests in this header; confidence must come from higher-level libstdc++ SIMD tests and target-specific build/test configurations that instantiate these templates under different x86 feature sets.
