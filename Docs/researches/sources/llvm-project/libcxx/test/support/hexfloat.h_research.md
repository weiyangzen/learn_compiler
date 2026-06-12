# Research: sources/llvm-project/libcxx/test/support/hexfloat.h

## Purpose
Emulates hexadecimal floating literals for tests that cannot rely on compiler support for native hexfloat literal syntax.

## Important APIs/data structures
`hexfloat<T>` stores a computed `T` value and converts implicitly to `T`. The constructor accepts a signed high mantissa component, an unsigned low component, and a binary exponent. Private `CountLeadingZeros` helps normalize the low component by nibble groups.

## Control flow
The constructor computes the sign from `m1`, derives a binary offset from the leading-zero count of `m0`, combines `m1` with scaled `m0`, then applies the requested exponent through `std::ldexp`.

## Dependencies
Uses `<climits>`, `<cmath>`, and `<cstddef>`.

## Integration points
Used by numeric tests that want readable values equivalent to hexfloat constants, for example `hexfloat<double>(0x10, 0xF5, -10)`.

## Risks
The emulation is specialized for test literals and does not parse strings or model every exact literal case. Precision depends on the target floating type and the intermediate `ldexp` operations.

## Test/build signals
Build success confirms no dependency on compiler hexfloat literal support. Runtime numeric tests compare the converted `T` value against expected behavior.
