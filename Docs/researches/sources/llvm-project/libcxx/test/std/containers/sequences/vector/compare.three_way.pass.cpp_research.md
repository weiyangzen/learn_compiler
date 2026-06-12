# Research: sources/llvm-project/libcxx/test/std/containers/sequences/vector/compare.three_way.pass.cpp

## Purpose
This file researches libc++ conformance coverage for C++20 three-way comparison behavior in the generic `std::vector<T>` conformance tests. It is a focused test asset rather than production container code: the source constructs representative vectors, allocators, ranges, iterators, or proxy references and checks the observable standard-library contract with assertions, compile-time predicates, or expected diagnostics.
The local synopsis and annotations identify the contract under test: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `<vector>`; `class vector`; `template<class T, class Allocator>`; `constexpr synth-three-way-result<T> operator<=>(const vector<T, Allocator>& x,`; `const vector<T, Allocator>& y);`.

## Important APIs/Data Structures
- Standard-library surfaces exercised: `std::vector`.
- The central data structure is `std::vector<T>` with representative element types, allocator variants, and iterator/range inputs chosen to exercise the relevant standard wording.
- Standard headers included: `<cassert>`, `<vector>`.
- Local test support included: `"test_container_comparisons.h"`.
- Visible helper/test entry points: `main`.
- Important assertion/helper calls observed: `assert`, `static_assert`, `test`, `test_sequence_container`.

## Control Flow
`main` invokes the local test function(s), then returns zero after all runtime assertions pass.
Where supported by `TEST_STD_VER`, the same scenario is also evaluated through `static_assert`, which catches constexpr regressions separately from runtime execution.

## Dependencies
This file depends on the libc++ test runner conventions for suffixes such as `.pass.cpp`, `.compile.pass.cpp`, and `.verify.cpp`, plus the lit annotations embedded in top-of-file comments.
It directly includes `<cassert>`, `<vector>`, `"test_container_comparisons.h"`.

## Integration Points
The report path mirrors the source path so this file can be reconciled one-to-one by the research index: `Docs/researches/sources/llvm-project/libcxx/test/std/containers/sequences/vector/compare.three_way.pass.cpp_research.md`.
Within libc++, the source integrates with the `std/containers/sequences/vector` test tree and validates behavior implemented by the `<vector>` header under multiple language modes and test configurations.

## Risks
- The main risk is accidentally testing generic vector behavior while missing allocator, iterator category, or specialization-specific edge cases encoded in the local helpers.

## Test/Build Signals
- The `.pass` suffix means the libc++ test runner builds and executes the file, with `assert` and `static_assert` failures reporting regressions.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Contains `static_assert` coverage, often including constexpr execution in newer standard modes.
- Runtime `assert` checks compare size, capacity, element values, iterator positions, allocator identity, or exception postconditions.
