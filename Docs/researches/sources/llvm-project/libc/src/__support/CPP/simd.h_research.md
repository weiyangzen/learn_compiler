# Research: sources/llvm-project/libc/src/__support/CPP/simd.h

## Purpose
Provides Clang extended-vector based SIMD aliases and operations for libc math/vector support.

## Important APIs/Data Structures
Defines `fixed_size_simd`, `simd`, `simd_mask`, `simd_size`, `is_simd`, `is_simd_mask`, element type traits, casts, reductions, min/max/abs/fma/rounding helpers, load/store, masked load/store, gather/scatter, compress, splat, iota, select, concat, and split.

## Control Flow
Most APIs are constexpr templates over ext-vector types. Operations map to vector expressions and builtins; helpers extend, concatenate, split, or reduce lanes with compile-time index sequences.

## Dependencies
Depends on stdint proxy, algorithm, limits, tuple, type_traits, utility integer sequences, attributes/config, and compiler support for `clang::ext_vector_type`.

## Integration Points
Integrated through the `simd` CMake header target and gated at the top-level by vector compiler support for mathvec. Used by vectorized math implementations.

## Risks
Requires Clang vector extensions and has target-dependent native vector sizing. Mask and memory operations need careful alignment and lane-count assumptions.

## Test/Build Signals
Build signal is `LIBC_COMPILER_HAS_EXT_VECTOR_TYPE` enabling vector paths and successful compilation of SIMD math users; tests should cover scalar fallback-size and native vector sizes.
