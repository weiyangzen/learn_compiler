# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/compare.three_way.verify.cpp

## Purpose
This file is a libc++ negative compile-time diagnostic test for three-way comparison semantics. It focuses on compare.three way behavior for `std::array` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<array>`; `template<class T, size_t N>`.

## Important APIs/Data Structures
- <array>
- template<class T, size_t N>
- constexpr synth-three-way-result<T>
- operator<=>(const array<T, N>& x, const array<T, N>& y);
- arrays with different sizes should not compare
- Primary container under test: `std::array`.
- Local named helpers/types include `T`.

## Control Flow
- This is a negative compile test: it intentionally forms invalid code and relies on verifier annotations instead of a successful runtime path.
- Local helpers/data types in play: `T`.

## Dependencies
- Standard/library headers: `<array>`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::array` under `test/std/containers/sequences`.
- Integrates with C++20 comparison category machinery and the container relational operator surface.
- Runs through libc++ verify-test infrastructure where expected diagnostics are part of the pass condition.

## Risks
- Diagnostic wording and expected-error line placement are fragile when implementation constraints or compiler diagnostics change.
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.

## Test/Build Signals
- Expected result: compilation fails with annotated diagnostics; verifier comments are the success oracle.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Observed checks: 2 verifier expectation comments for diagnostics.
