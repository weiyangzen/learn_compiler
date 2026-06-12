# Research: sources/llvm-project/libcxx/include/__cxx03/__random/log2.h

## Purpose
Provides an internal compile-time integer log2 helper used by random engines and distributions to compute bit widths and draw counts.

## Important APIs/Data Structures
Defines recursive `__log2_imp` specializations and public `template <class _UIntType, _UIntType _Xp> struct __log2` with a `value` constant. It supports `unsigned long long` and, when available, `__uint128_t` through type selection.

## Control Flow
The recursive implementation shifts the input right until it reaches zero, counting recursion depth in `_Rp`. The public wrapper chooses an internal unsigned type large enough for the requested input type, including 128-bit when configured.

## Dependencies
Includes `conditional`, `cstddef`, and libc++ config macros. It is compile-time only and has no runtime code.

## Integration Points
Used by `generate_canonical`, `independent_bits_engine`, and `uniform_int_distribution` bit extraction logic to map engine ranges to usable bit counts.

## Risks
Off-by-one errors directly bias random bit extraction. Platform conditionals for 128-bit support must match the types enabled elsewhere in libc++ random validation.

## Test/Build Signals
Compile-time static assertions should verify values for 0, 1, powers of two, one less/greater than powers of two, max 64-bit values, and 128-bit values when enabled.
