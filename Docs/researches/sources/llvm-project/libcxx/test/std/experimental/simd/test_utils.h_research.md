# Research: sources/llvm-project/libcxx/test/std/experimental/simd/test_utils.h

## Purpose
This shared helper header supplies reusable type lists, ABI iteration, and assertion helpers for the experimental SIMD tests in this listed subset.

## Important APIs/data structures
Primary APIs/data structures: `std::experimental::parallelism_v2`, `std::size_t`, `std::index_sequence`, `std::void_t`, `std::declval`, `std::array`, `ex::simd_abi::fixed_size`, `ex::simd_abi::deduce_t`, `ex::simd_abi::scalar`, `ex::simd_abi::native`, `ex::simd_abi::compatible`, `ex::simd`, `ex::simd_mask`, `std::experimental::parallelism_v2::simd`, `std::experimental::parallelism_v2::simd_mask`, `simd_abi`, `T`, `F`. Standard headers under test or support: `<array>`, `<cassert>`, `<cstddef>`, `<experimental/simd>`, `<type_traits>`, `<utility>`. Template coverage is significant: 13 template declaration(s) appear in the source. SIMD aliases and ABI tags are central because the test validates type aliases across scalar, native, compatible, fixed-size, or deduced ABI forms.

## Control flow
Template helpers are instantiated by including tests. `test_all_simd_abi` applies a supplied functor across arithmetic types and ABI variants, while assertion helpers loop over lanes and compare expected values.

## Dependencies
Includes: <array>, <cassert>, <cstddef>, <experimental/simd>, <type_traits>, <utility>, "type_algorithms.h". Local test helpers are part of the source-level dependency surface: "type_algorithms.h".

## Integration points
Integrated as a libc++ `experimental SIMD parallelism support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. `type_algorithms.h` supplies compile-time type-list iteration for broad template instantiation coverage. Because the API is experimental, availability and namespace wiring are part of the integration contract.

## Risks
SIMD coverage can be sensitive to ABI availability, vector width limits, narrowing conversions, and compile-time cost.

## Test/build signals
Runtime signal: 4 `assert` call(s) must hold when the compiled test is run.
