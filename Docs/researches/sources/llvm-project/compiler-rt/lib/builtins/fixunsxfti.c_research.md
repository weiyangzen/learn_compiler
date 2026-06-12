# Research: sources/llvm-project/compiler-rt/lib/builtins/fixunsxfti.c

## Purpose
Implements `__fixunsxfti`, converting extended precision floating-point input to a unsigned 128-bit integer with truncation toward zero.

## Important APIs/Data Structures
Exports `__fixunsxfti` and, on some ARM EABI single/double variants, companion `__aeabi_*` aliases or wrappers. The shared-template variants define a precision macro and destination integer type before including `hand-coded extended-precision conversion logic`.

## Control Flow
The conversion checks the source exponent to handle values whose magnitude is below one, extracts the significand with its implicit bit, shifts it according to the unbiased exponent, applies sign for signed conversions, and saturates/returns implementation-defined boundary results according to compiler-rt helper semantics for out-of-range inputs.

## Dependencies
Depends on `fp_lib.h`/`int_lib.h` and `hand-coded extended-precision conversion logic` as indicated by the file. Extended `xf` variants inline the decoding because x87 layout differs from the normal fp template path.

## Integration Points
Used by compiler-generated casts from floating types to integer types on soft-float or ABI-compatible runtime paths.

## Risks
Out-of-range inputs, NaNs, infinities, and exact boundary values are the major risks. For unsigned conversions, negative input handling must match compiler-rt/libgcc expectations. For signed conversions, minimum-value boundaries are especially sensitive.

## Test/Build Signals
Build signal is export of `__fixunsxfti` and any ABI aliases. Runtime tests should cover fractional truncation, negative values, zero, one, maximum in-range integer, just-out-of-range values, infinities, and NaNs.
