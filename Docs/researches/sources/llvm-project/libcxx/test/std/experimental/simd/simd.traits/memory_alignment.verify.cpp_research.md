# Research: sources/llvm-project/libcxx/test/std/experimental/simd/simd.traits/memory_alignment.verify.cpp

## Purpose
This negative compile test verifies diagnostics for <experimental/simd>; template <class T, class U = typename T::value_type> struct memory_alignment;; template <class T, class U = typename T::value_type>; inline constexpr std::size_t memory_alignment_v = memory_alignment<T, U>::value; in the experimental SIMD parallelism support area. It is intended to fail in specific annotated ways under libc++ verify testing.

## Important APIs/data structures
Primary APIs/data structures: `std::size_t`, `std::experimental::parallelism_v2`, `ex::memory_alignment`, `ex::native_simd`, `ex::native_simd_mask`, `ex::memory_alignment_v`, `std::experimental::parallelism_v2::simd`, `std::experimental::parallelism_v2::simd_mask`, `simd_abi`, `T`, `U`, `memory_alignment`. Standard headers under test or support: `<experimental/simd>`. Template coverage is significant: 2 template declaration(s) appear in the source.

## Control flow
Execution enters `main`, constructs the API objects under test, performs operations, and returns 0 after assertions; the source has 33 brace-delimited blocks. The verify harness matches annotated `expected-*` comments against compiler diagnostics instead of relying on runtime execution.

## Dependencies
Includes: <experimental/simd>. Lit directives: UNSUPPORTED: c++03, c++11, c++14.

## Integration points
Integrated as a libc++ `experimental SIMD parallelism support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
SIMD coverage can be sensitive to ABI availability, vector width limits, narrowing conversions, and compile-time cost. Verify tests are brittle when compiler diagnostic wording or line mapping changes; annotations must remain aligned with the failing expressions.

## Test/build signals
Lit/build directives: UNSUPPORTED: c++03, c++11, c++14. Negative-test signal: 8 expected diagnostic annotation(s) must match compiler output.
