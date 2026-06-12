# Research: sources/llvm-project/libcxx/test/std/experimental/simd/simd.class/simd_unary.pass.cpp

## Purpose
This libc++ conformance test exercises <experimental/simd>; simd& operator++() noexcept;; simd operator++(int) noexcept;; simd& operator--() noexcept; for experimental SIMD parallelism support. It checks that the public API compiles and that the specified observable behavior matches the standard-library contract.

## Important APIs/data structures
Primary APIs/data structures: `std::experimental::parallelism_v2`, `std::size_t`, `std::array`, `std::false_type`, `std::void_t`, `std::declval`, `std::true_type`, `std::is_integral_v`, `ex::simd_size_v`, `ex::simd`, `ex::simd_abi::compatible`, `std::experimental::parallelism_v2::simd`, `std::experimental::parallelism_v2::simd_mask`, `simd_abi`, `T`, `CheckSimdPrefixIncrementOperator`, `SimdAbi`, `CheckSimdPostfixIncrementOperator`. Standard headers under test or support: `<experimental/simd>`. Template coverage is significant: 20 template declaration(s) appear in the source.

## Control flow
Execution enters `main`, constructs the API objects under test, performs operations, and returns 0 after assertions; the source has 33 brace-delimited blocks. Compile-time checks use 10 `static_assert` statement(s).

## Dependencies
Includes: "../test_utils.h", <experimental/simd>. Local test helpers are part of the source-level dependency surface: "../test_utils.h". Lit directives: UNSUPPORTED: c++03, c++11, c++14; XFAIL: target=armv7-unknown-linux-gnueabihf.

## Integration points
Integrated as a libc++ `experimental SIMD parallelism support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
SIMD coverage can be sensitive to ABI availability, vector width limits, narrowing conversions, and compile-time cost.

## Test/build signals
Lit/build directives: UNSUPPORTED: c++03, c++11, c++14; XFAIL: target=armv7-unknown-linux-gnueabihf. Compile-time signal: 10 `static_assert` check(s) must instantiate successfully.
