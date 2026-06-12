# Research: sources/llvm-project/libcxx/test/std/numerics/bit/bit.pow.two/bit_ceil.verify.cpp

## Purpose
This C++20 verification test ensures `std::bit_ceil` diagnoses constant-evaluation overflow. It intentionally calls `bit_ceil(max)` for unsigned types where the next power of two is not representable.

## Important APIs/Data Structures
The central API is `std::bit_ceil`. Template `toobig<T>()` compares `std::bit_ceil(std::numeric_limits<T>::max())` with zero and is used only inside `static_assert`s expected to fail. Struct and enum declarations exist as local type fixtures but are not used by the final checks.

## Control Flow
`main()` contains a sequence of `static_assert(toobig<T>())` calls for built-in unsigned types and fixed-width unsigned aliases. Each line carries an `expected-error` annotation requiring Clang's verify mode to see a non-constant-expression diagnostic.

## Dependencies
The file includes `<bit>`, `<cassert>`, `<cstddef>`, `<cstdint>`, and `<limits>`. It relies on libc++/Clang's verify harness recognizing `expected-error` comments.

## Integration Points
This file complements `bit_ceil.pass.cpp` by covering ill-formed constant evaluation rather than successful runtime behavior. It is part of the libc++ lit verify test suite and is disabled before C++20.

## Risks
Diagnostic wording can be compiler-sensitive, so the expected text is intentionally broad around "static assertion expression is not an integral constant expression." Runtime overflow behavior is not tested here.

## Test/Build Signals
The test passes only when every annotated assertion produces the expected compile-time failure. If it compiles, `bit_ceil` is incorrectly accepted in constant evaluation for overflow.
