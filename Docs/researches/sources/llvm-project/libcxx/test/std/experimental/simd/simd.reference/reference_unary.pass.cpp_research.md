# Research: sources/llvm-project/libcxx/test/std/experimental/simd/simd.reference/reference_unary.pass.cpp

## Purpose
This libc++ conformance test exercises <experimental/simd>; reference operator++() && noexcept;; value_type operator++(int) && noexcept;; reference operator--() && noexcept; for experimental SIMD parallelism support. It checks that the public API compiles and that the specified observable behavior matches the standard-library contract.

## Important APIs/data structures
Primary APIs/data structures: `std::experimental::parallelism_v2`, `std::size_t`, `ex::simd`, `std::experimental::parallelism_v2::simd`, `std::experimental::parallelism_v2::simd_mask`, `simd_abi`, `T`, `CheckSimdReferenceUnaryOperators`, `SimdAbi`. Standard headers under test or support: `<experimental/simd>`. Template coverage is significant: 2 template declaration(s) appear in the source.

## Control flow
Execution enters `main`, constructs the API objects under test, performs operations, and returns 0 after assertions; the source has 3 brace-delimited blocks. Compile-time checks use 4 `static_assert` statement(s). Runtime checks use 4 `assert` call(s).

## Dependencies
Includes: "../test_utils.h", <experimental/simd>. Local test helpers are part of the source-level dependency surface: "../test_utils.h". Lit directives: UNSUPPORTED: c++03, c++11, c++14.

## Integration points
Integrated as a libc++ `experimental SIMD parallelism support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
SIMD coverage can be sensitive to ABI availability, vector width limits, narrowing conversions, and compile-time cost.

## Test/build signals
Lit/build directives: UNSUPPORTED: c++03, c++11, c++14. Runtime signal: 4 `assert` call(s) must hold when the compiled test is run. Compile-time signal: 4 `static_assert` check(s) must instantiate successfully.
