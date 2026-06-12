# Research: sources/gcc/libstdc++-v3/include/bits/vec_ops.h

## Purpose
This header is an internal C++26 `<simd>` utility layer for manipulating compiler vector builtins. It provides the type traits, casts, lane accessors, concatenation/splitting helpers, zero-padding, bitwise operations, and shuffle-based vector transforms needed by higher-level `std::simd` code.

## Important APIs/Data Structures
The foundational concepts and aliases are:

- `__vec_builtin_type_bytes` and `__vec_builtin_type` for creating GNU vector builtin types,
- `__vec_builtin_of` and `__vec_builtin` for constraining those types,
- `__vec_value_type` and `__width_of` for lane-type and lane-count introspection,
- `__resize_vec_builtin_t`, `__half_vec_builtin_t`, and `__double_vec_builtin_t` for shape changes.

Important helper functions include `__vec_bit_cast`, `__vec_get`, `__vec_set`, `__vec_concat`, `__vec_concat_sized`, `__vec_split_lo`, `__vec_split_hi`, `__vec_zero_pad_to`, `__vec_cast`, `__vec_mask_cast`, and the bitwise helpers `__vec_xor`, `__vec_or`, `__vec_and`, `__vec_andnot`, and `__vec_not`.

`_VecOps<_TV, _Np, ...>` is the high-level shuffle helper. It provides lane-pattern operations such as broadcasting to even/odd lanes, all/any/none mask checks, extraction, neighbor swapping, even/odd duplication, overwriting even/odd lanes, and compile-time constant-lane checks.

## Control Flow
The file is heavily gated:

- it only exists for `__cplusplus >= 202400L`,
- many functions branch on `if consteval` to work around compiler restrictions in constant evaluation,
- `__vec_cast` has an x86-specific F16C/AVX512FP16 workaround path and otherwise falls back to `__builtin_convertvector`,
- zero-padding either returns the original vector, packs through an integer builtin, or recursively concatenates with a zero vector until the target size is reached.

Shuffle-heavy operations use `__builtin_shufflevector` with compile-time-generated index sequences. `__vec_concat_sized` recursively combines partial vectors into a power-of-two-sized result, explicitly aiming for a balanced concat tree rather than a naïve linear chain.

## Dependencies
The file depends on `simd_details.h`, `<bit>`, and `bits/utility.h`. It also relies on compiler builtins such as `__builtin_bit_cast`, `__builtin_convertvector`, `__builtin_shufflevector`, and `__builtin_constant_p`, plus architecture/configuration macros like `_GLIBCXX_X86` and `_GLIBCXX_CLANG`.

## Integration Points
This header is internal support code for the `<simd>` implementation. Higher-level simd masks, conversions, ABI-specific specializations, and lane-rearrangement algorithms depend on these helpers rather than spelling raw vector builtin operations directly.

It also connects to arch-trait logic through `_ArchTraits`, especially in conversion code that needs target-specific instruction selection.

## Risks
The biggest risks are compiler- and architecture-specific behavior. This file assumes particular semantics for GNU vector builtins and compensates for known GCC/Clang constexpr and codegen quirks. Those workarounds are necessary, but they also create portability and maintenance pressure.

Another risk is silent shape mismatch. Many helpers rely on lane counts being powers of two or on mask lanes being `0`/`-1`. Those are encoded in constraints and comments, but misuse elsewhere in `<simd>` could still produce hard-to-debug failures or suboptimal codegen.

## Test/Build Signals
Important signals include:

- successful C++26 `<simd>` builds on GCC and Clang,
- constexpr tests for lane get/set, shuffle operations, and constant-known predicates,
- architecture-specific conversion tests, especially x86 half-precision conversion paths,
- and codegen/performance checks confirming shuffle and cast helpers lower to expected vector instructions.

Because this file is internal and compiler-builtin-heavy, many regressions appear only in backend-specific test coverage rather than generic library unit tests.
