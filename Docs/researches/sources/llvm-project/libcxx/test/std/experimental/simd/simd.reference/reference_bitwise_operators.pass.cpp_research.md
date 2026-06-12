# Research: sources/llvm-project/libcxx/test/std/experimental/simd/simd.reference/reference_bitwise_operators.pass.cpp

## Purpose
This libc++ conformance test exercises <experimental/simd>; template<class U> reference|=(U&& x) && noexcept;; template<class U> reference&=(U&& x) && noexcept;; template<class U> reference^=(U&& x) && noexcept; for experimental SIMD parallelism support. It checks that the public API compiles and that the specified observable behavior matches the standard-library contract.

## Important APIs/data structures
Primary APIs/data structures: `std::experimental::parallelism_v2`, `std::forward`, `std::size_t`, `std::bit_and`, `std::bit_or`, `std::bit_xor`, `ex::simd`, `ex::simd_mask`, `std::experimental::parallelism_v2::simd`, `std::experimental::parallelism_v2::simd_mask`, `simd_abi`, `U`, `AndAssign`, `OrAssign`, `XorAssign`. Standard headers under test or support: `<experimental/simd>`, `<functional>`. Template coverage is significant: 13 template declaration(s) appear in the source.

## Control flow
Execution enters `main`, constructs the API objects under test, performs operations, and returns 0 after assertions; the source has 27 brace-delimited blocks. Compile-time checks use 2 `static_assert` statement(s). Runtime checks use 2 `assert` call(s).

## Dependencies
Includes: <experimental/simd>, <functional>, "../test_utils.h". Local test helpers are part of the source-level dependency surface: "../test_utils.h". Lit directives: UNSUPPORTED: c++03, c++11, c++14.

## Integration points
Integrated as a libc++ `experimental SIMD parallelism support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
SIMD coverage can be sensitive to ABI availability, vector width limits, narrowing conversions, and compile-time cost.

## Test/build signals
Lit/build directives: UNSUPPORTED: c++03, c++11, c++14. Runtime signal: 2 `assert` call(s) must hold when the compiled test is run. Compile-time signal: 2 `static_assert` check(s) must instantiate successfully.
