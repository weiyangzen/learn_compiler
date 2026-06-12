# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/compare.verify.cpp

## Purpose
This file is a libc++ negative compile-time diagnostic test for comparison operator semantics. It focuses on compare behavior for `std::array` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<array>`; `template <class T, size_t N>`.

## Important APIs/Data Structures
- <array>
- template <class T, size_t N>
- bool operator==(const array<T,N>& x, const array<T,N>& y);    // constexpr in C++20
- bool operator!=(const array<T,N>& x, const array<T,N>& y);    // removed in C++20
- bool operator<(const array<T,N>& x, const array<T,N>& y);     // removed in C++20
- bool operator>(const array<T,N>& x, const array<T,N>& y);     // removed in C++20
- bool operator<=(const array<T,N>& x, const array<T,N>& y);    // removed in C++20
- bool operator>=(const array<T,N>& x, const array<T,N>& y);    // removed in C++20
- Primary container under test: `std::array`.
- Local named helpers/types include `NoCompare`, `T`.

## Control Flow
- This is a negative compile test: it intentionally forms invalid code and relies on verifier annotations instead of a successful runtime path.
- Local helpers/data types in play: `NoCompare`, `T`, `test`.

## Dependencies
- Standard/library headers: `<array>`.
- libc++ test-support headers: `"test_macros.h"`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::array` under `test/std/containers/sequences`.
- Runs through libc++ verify-test infrastructure where expected diagnostics are part of the pass condition.

## Risks
- Diagnostic wording and expected-error line placement are fragile when implementation constraints or compiler diagnostics change.

## Test/Build Signals
- Expected result: compilation fails with annotated diagnostics; verifier comments are the success oracle.
- Observed checks: 3 verifier expectation comments for diagnostics.
