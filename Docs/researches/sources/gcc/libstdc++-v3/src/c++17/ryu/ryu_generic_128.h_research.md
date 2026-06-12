# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/ryu_generic_128.h

## Purpose
Declares the public-facing data structure and serializer entry point for libstdc++'s generic 128-bit Ryu formatting path.

## Important APIs/Data Structures
- `FD128_EXCEPTIONAL_EXPONENT`: sentinel exponent used to represent NaN/Infinity cases.
- `struct floating_decimal_128`: decimal mantissa/exponent/sign triple.
- `int generic_to_chars(const floating_decimal_128, char*)`: serializer contract.

## Control Flow
No executable control flow is present. The header documents usage expectations: callers must not cast arbitrary floating values to a different type before conversion and may use lower-level generic conversion on raw IEEE-style bit patterns.

## Dependencies
- Requires `uint128_t` and `int32_t` to be available in the including context.
- Matched with the implementation in `generic_128.c`.

## Integration Points
This header is the small API surface that other formatting code can include without importing the much larger table-heavy `generic_128.h`. It separates the stable representation contract from the implementation internals.

## Risks
- The comment explicitly notes that upstream uses `extern "C"` declarations, but libstdc++ intentionally omits that to preserve internal linkage in anonymous namespaces. That divergence is maintenance-sensitive.
- The sentinel exponent contract must remain consistent with `generic_128.c`.

## Test/Build Signals
- Documents a 53-character maximum output buffer requirement, which is a concrete ABI/use-site constraint for callers.
