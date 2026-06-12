# Research: sources/llvm-project/flang/unittests/Evaluate/uint128.cpp

## Purpose
This standalone test validates Flang's portable `UnsignedInt128` implementation against 64-bit expectations and, when available, native `__uint128_t` behavior.

## Important APIs/Data Structures
- `Fortran::common::UnsignedInt128` is aliased as `U128`.
- Local helpers `ToNative()` and `FromNative()` convert between `U128` and `__uint128_t`.
- Test helpers cover unary, comparison, bitwise, shift, arithmetic, division, and modulo operators.
- `MATCH` and `TEST` report mismatches through the Flang nongtest harness.

## Control Flow
The first `Test()` overload validates single-operand behavior and simple division identities. The second compares two-operand 64-bit results against native 64-bit operations. If native 128-bit support is available, `TestVsNative()` checks a matrix of 128-bit values and operations against `__uint128_t`. `main()` drives fixed and generated cases.

## Dependencies
The file includes `flang/Common/uint128.h`, `flang/Testing/testing.h`, LLVM raw streams, and `<cinttypes>`. Native 128-bit comparisons depend on compiler support for `__uint128_t`.

## Integration Points
`UnsignedInt128` supports wide integer arithmetic in Flang common/evaluate code, including integer constants and bit-level operations beyond native 64-bit range.

## Risks
When native 128-bit support is unavailable, the strongest oracle path is not compiled, reducing coverage. Shift tests must avoid undefined native shifts by counts outside the supported range.

## Test/Build Signals
The `uint128` target is declared in `Evaluate/CMakeLists.txt`. Passing indicates the portable wide-integer implementation tracks native behavior for the exercised operations.
