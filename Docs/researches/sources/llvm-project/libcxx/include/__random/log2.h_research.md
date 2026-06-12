# Research: sources/llvm-project/libcxx/include/__random/log2.h

## Purpose
Provides a compile-time integer base-2 logarithm helper for random engine range calculations.

## Important APIs/Data Structures
Defines `__log2_imp<_UIntType, _Xp, _Rp>` specializations for unsigned long long, optional `__uint128_t`, and wrapper `__log2<_UIntType, _Xp>`.

## Control Flow
Recursive template instantiation scans from the highest bit position down until it finds a set bit. A special case for zero returns `_Rp + 1`. The wrapper chooses unsigned long long or 128-bit implementation depending on type size and platform support.

## Dependencies
Depends on `__config`, `size_t`, and conditional type traits.

## Integration Points
Used by `generate_canonical` and `independent_bits_engine` to determine how many bits a URNG range contributes.

## Risks
The zero special case is non-obvious and tied to callers' range logic. Lack of 128-bit support forces unsigned-long-long calculations for wider types.

## Test/Build Signals
Compile-time tests should verify values for powers of two, non-powers, zero, maximum-width inputs, and conditional 128-bit inputs.
