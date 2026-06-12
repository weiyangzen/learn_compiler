# Research: sources/llvm-project/libcxx/include/__numeric/exclusive_scan.h

## Purpose
Implements sequential `std::exclusive_scan` overloads for C++17 and later.

## Important APIs/data structures
The header defines `exclusive_scan(first, last, result, init, binary_op)` and the overload defaulting to `std::plus<>`.

## Control flow
For each input element, the algorithm writes the current prefix value before incorporating the current input. It uses a temporary to compute the next prefix while preserving the value that must be emitted.

## Dependencies
It depends on `std::plus<>`, configuration macros, and `std::move`.

## Integration points
Included by `<numeric>` as the non-policy sequential implementation; policy-based overloads are handled separately by PSTL.

## Risks
The implementation assumes a writable output range of sufficient length. Binary operation order is sequential here, unlike parallel policy overloads. Moving `init` into output can affect move-sensitive types.

## Test/build signals
Tests should cover empty ranges, custom operations, output iterator behavior, move-only accumulator-like values where supported, constexpr C++20 use, and C++17 availability gating.
