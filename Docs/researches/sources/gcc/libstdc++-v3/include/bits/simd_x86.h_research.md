# Research: sources/gcc/libstdc++-v3/include/bits/simd_x86.h

## Purpose
This header contains x86-specific support code for libstdc++’s C++26 `<simd>` implementation. It provides target-gated helpers for vector-mask inspection, comparisons, blends, conversions, and masked loads/stores using GCC x86 builtins spanning SSE, AVX, AVX2, AVX512, BMI/BMI2, and FP16 extensions.

## Important APIs/data structures
- Low-level mask inspection helpers:
  - `__x86_movmsk`
  - `__x86_vec_is_zero`
  - `__x86_vec_testz`
  - `__x86_vec_testc`
  - `__x86_vecmask_all`, `__x86_vecmask_any`, `__x86_vecmask_none`
- Comparison and classification helpers:
  - `_X86Cmp`
  - `__x86_bitmask_cmp`
  - `__x86_bitmask_isinf`
- Representation/conversion helpers:
  - `__x86_bit_to_vecmask`
  - `__x86_bitmask_blend`
  - `__x86_cvt_f16c`
  - `__x86_swizzle4x64_acbd`
  - `__x86_cvt_vecmask`
- Memory helpers:
  - `__x86_masked_load` overloads for AVX512 bitmask loads and AVX/AVX2 vector-mask loads
  - `__x86_masked_store` overloads for the matching store paths
- Type adapters such as `__x86_intrin_int`, `__x86_intrin_type`, and `__x86_intel_intrin_value_type` normalize builtin and Intel intrinsic types across element widths.

## Control flow
- The file is hard-gated to x86 via `_GLIBCXX_X86`; non-x86 inclusion is an error.
- Most helpers use width- and feature-based branching:
  - small vectors may be zero-padded to 128 bits and retried,
  - general-register-sized masks use integer bit-casts,
  - larger vectors choose SSE4.1 `ptest`, AVX2/AVX512 compare, blend, load, or store builtins when available,
  - fallback paths use movemask extraction or recursive splitting/concatenation.
- Predicate helpers (`__x86_vecmask_all/any/none`) normalize partial-width masks by masking off invalid bits before testing.
- Comparison helpers dispatch on element category:
  - floating-point comparisons route through AVX512 mask compare builtins or float16 conversion fallback,
  - integral comparisons choose signed or unsigned compare builtins based on lane type.
- Masked load/store helpers recurse for oversized vectors and may convert value types before or after the intrinsic operation when source/destination element sizes differ.
- Some conversions exploit specific x86 idioms, such as `packsswb` for short-to-byte mask conversion and F16C/AVX512FP16 intrinsics for float16 translations.

## Dependencies
- Includes `vec_ops.h` and assumes the larger `<simd>` internal type system is already in scope.
- Uses target pragmas to enable the required builtin families: `avx2,bmi,bmi2,avx512vl,avx512bw,avx512dq,avx10.2`.
- Relies on `_ArchTraits` and `_TargetTraits` feature queries to choose legal code paths at compile time.

## Integration points
- `simd_mask.h` calls into this header for runtime `all_of`/`any_of`/`none_of` tests on vector-mask representations and for some mask representation conversions.
- `simd_vec.h` depends on these helpers for x86 comparison fast paths, mask-based selection/blending, float16 conversion, and masked load/store implementations.
- Intel intrinsic conversion support in `simd_vec.h` uses the type-normalization aliases defined here to ensure builtin-vector and intrinsic element types line up.

## Risks
- The file is highly backend-coupled; semantic correctness depends on exact builtin signatures, feature guards, and assumptions about how GCC lowers vector builtins.
- Partial masks and sub-128-bit vectors require careful padding and valid-bit masking; mistakes there would silently corrupt predicates or masked memory behavior.
- There are multiple fallback ladders for the same operation, so different CPUs or compiler feature models can exercise very different code paths.
- Comments document caveats such as duplicated bits for 2-byte movemask forms and unsupported ZMM movemask inputs, highlighting representation edge cases.
- Some helpers are marked with `TODO` or bug-workaround comments, notably vector-mask conversion coverage and PR121688 around float16 conversion.

## Test/build signals
- Build participation requires both C++26 and x86 target configuration.
- The explicit target pragma and many `static_assert`s show this file is intended to be compiled only where the corresponding GCC builtins are understood.
- The code contains architecture-specific fallback structure that is best validated with target-matrix testing across SSE4.1, AVX2, AVX512VL/BW/DQ, BMI2, and FP16-capable machines/toolchains.
- Comments referencing PR121688 and movemask caveats provide concrete regression hotspots for future compiler or backend upgrades.
