# Research: sources/gcc/libstdc++-v3/include/bits/simd_details.h

## Purpose
`simd_details.h` is the internal trait and ABI backbone for libstdc++'s `<simd>` implementation. It defines vectorizable-type concepts, canonical type normalization, ABI-tag representations, target/optimization trait capture, ABI deduction/rebinding, conversion rules, common concepts, and low-level helper utilities used by the rest of the SIMD headers.

## Important APIs/data structures
- Core concepts: `__vectorizable_scalar`, `__vectorizable`, `__abi_tag`, `__scalar_abi_tag`, `__static_sized_range`, `__value_preserving_convertible_to`, `__loadstore_convertible_to`, `__simd_vec_type`, `__simd_mask_type`, `__simd_floating_point`, `__simd_integral`, and related generator/permutation concepts.
- ABI model types:
  `_AbiVariant`,
  `_ScalarAbi<_Np>`,
  `_Abi<_Np, _Nreg, _Var>`,
  `_Abi_t<...>`,
  `_InvalidAbi`,
  `__native_abi_t<_Tp>`,
  `__deduce_abi_t<_Tp, _Np>`.
- Type normalization helpers:
  `__integer_from<_Bytes>`,
  `_UInt<_Bytes>`,
  `_Bitmask<_NBits>`,
  `__canonical_vec_type<T>`.
- Target/config capture:
  `_OptTraits`,
  `_ArchTraits`,
  `_TargetTraits`,
  `__native_abi`,
  `__deduce_abi`,
  `__abi_rebind`.
- Public forward declarations and aliases:
  `basic_vec`,
  `vec`,
  `basic_mask`,
  `mask`,
  `__similar_mask`,
  `__similar_vec`,
  `__simd_vec_from_mask_t`.
- Miscellaneous helpers include `__value_preserving_cast`, `__highest_bit`, `__bit_foreach`, `__trivial_pair`, and the optimized partial-copy helper near the end of the file.

## Control flow
- The file starts by rejecting non-8-bit-byte targets, then defines generic concepts and helper aliases used to constrain all later `<simd>` APIs.
- ABI deduction proceeds in layers:
  canonicalize element types,
  determine native register shape via `__native_abi` using architecture traits,
  resize or rebind that ABI with `__deduce_abi` / `__abi_rebind`,
  then use the resulting tag in `basic_vec` / `basic_mask` aliases.
- On x86, `_ArchTraits` snapshots compiler target macros such as `__AVX2__`, `__AVX512F__`, `__AVX512FP16__`, and uses them in constexpr branches to choose native ABI width and mask representation.
- `_OptTraits` snapshots floating-point optimization and exception-handling flags to avoid ODR mismatches when inline code depends on compiler math options.
- Conversion concepts separate value-preserving conversions from explicit-but-non-preserving conversions; load/store APIs later consult `__loadstore_convertible_to` to decide whether `flag_convert` is required.
- Utility functions such as `__value_preserving_cast` enforce the value-preserving model at constant-evaluation time and trap or throw in test configurations when narrowing would change values.

## Dependencies
- Includes `<bit>`, `<concepts>`, `<cstdint>`, `<limits>`, `<span>`, `<cmath>`, and internal headers `bits/c++config.h`, `bits/stl_function.h`, and `bits/utility.h`.
- It is enabled only for `__cplusplus >= 202400L`.
- Architecture-specific behavior depends on preprocessor target macros, especially the x86 feature set.
- Later headers such as `simd_flags.h`, `simd_iterator.h`, and `simd_loadstore.h` depend directly on the concepts and aliases defined here.

## Integration points
- This header is effectively the shared vocabulary for the entire `<simd>` subsystem.
- `simd_flags.h` uses the alignment and conversion concepts.
- `simd_iterator.h` uses `__simd_size_type` and forward declarations of vector/mask types.
- `simd_loadstore.h` depends on range concepts, static-size detection, and `__loadstore_convertible_to`.
- `simd_vec.h` and mask/vector implementations consume the ABI-tag types and rebind helpers defined here.

## Risks
- The file captures architecture and optimization flags into types specifically to avoid ODR problems; any missed flag-sensitive behavior could produce link-time or runtime inconsistencies across translation units.
- ABI deduction is subtle, especially for masks, AVX-without-AVX2 cases, and bitmask versus vector-mask representations.
- The conversion model is strict by design; misuse can surface as hard compilation errors or constant-evaluation failures in code paths that appear superficially valid.
- x86-specific feature logic dominates the native fast path; non-x86 falls back to scalar ABI, so performance and behavior expectations differ significantly by target.
- Because the file is a dense web of concepts and aliases, small changes can cause broad diagnostics or overload-selection shifts elsewhere in `<simd>`.

## Test/build signals
- C++26 mode is mandatory.
- Architecture-parameterized tests matter: scalar fallback, SSE/AVX/AVX2, and AVX512 feature combinations each exercise different ABI deduction branches.
- Static assertion coverage is valuable because much of the file encodes invariants as concepts and `consteval` functions.
- Conversion tests should verify when `flag_convert` is required, when value-preserving casts succeed, and when explicit conversions are intentionally rejected.
