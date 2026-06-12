# Research: sources/llvm-project/libcxx/test/std/experimental/simd/simd.class/simd_ctor_broadcast.pass.cpp

## Purpose
This libc++ conformance test exercises <experimental/simd>; template<class U> simd(U&& value) noexcept; for experimental SIMD parallelism support. It checks that the public API compiles and that the specified observable behavior matches the standard-library contract.

## Important APIs/data structures
Primary APIs/data structures: `std::experimental::parallelism_v2`, `std::size_t`, `std::array`, `std::fill`, `std::move`, `std::is_unsigned_v`, `std::false_type`, `std::void_t`, `std::declval`, `std::true_type`, `std::is_same_v`, `ex::simd`, `ex::simd_size_v`, `ex::simd_abi::compatible`, `std::experimental::parallelism_v2::simd`, `std::experimental::parallelism_v2::simd_mask`, `simd_abi`, `U`. Standard headers under test or support: `<algorithm>`, `<experimental/simd>`. Template coverage is significant: 14 template declaration(s) appear in the source.

## Control flow
Execution enters `main`, constructs the API objects under test, performs operations, and returns 0 after assertions; the source has 23 brace-delimited blocks. Compile-time checks use 6 `static_assert` statement(s).

## Dependencies
Includes: <algorithm>, <experimental/simd>, "../test_utils.h". Local test helpers are part of the source-level dependency surface: "../test_utils.h". Lit directives: UNSUPPORTED: c++03, c++11, c++14; XFAIL: target=powerpc{{.*}}le-unknown-linux-gnu.

## Integration points
Integrated as a libc++ `experimental SIMD parallelism support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
SIMD coverage can be sensitive to ABI availability, vector width limits, narrowing conversions, and compile-time cost.

## Test/build signals
Lit/build directives: UNSUPPORTED: c++03, c++11, c++14; XFAIL: target=powerpc{{.*}}le-unknown-linux-gnu. Compile-time signal: 6 `static_assert` check(s) must instantiate successfully.
