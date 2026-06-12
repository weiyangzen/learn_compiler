# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/compare.three_way.pass.cpp

## Purpose
This file is a libc++ runtime and/or constexpr conformance test for three-way comparison semantics. It focuses on compare.three way behavior for `std::array` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<array>`; `template<class T, size_t N>`.

## Important APIs/Data Structures
- <array>
- template<class T, size_t N>
- constexpr synth-three-way-result<T>
- operator<=>(const array<T, N>& x, const array<T, N>& y);
- The container should fulfill `std::three_way_comparable`
- Implementation detail of `test_sequence_container_array_spaceship`
- Tests the `operator<=>` on sequence containers `array`
- `LessAndEqComp` does not have `operator<=>`. Ordering is synthesized based on `operator<`
- Primary container under test: `std::array`.
- Local named helpers/types include `T`, `test_sequence_container_array_spaceship_with_type`, `test_sequence_container_array_spaceship`.

## Control Flow
- `main` invokes local helper tests, constructs representative containers, mutates or observes them, and uses assertions to validate the specified contract.
- Shared range-constructor/range-modifier harnesses validate contents, constraints, and libc++ invariants for the deque specialization.
- Local helpers/data types in play: `T`, `test_sequence_container_array_spaceship_with_type`, `test_sequence_container_array_spaceship`.

## Dependencies
- Standard/library headers: `<array>`, `<cassert>`.
- libc++ test-support headers: `"test_comparisons.h"`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::array` under `test/std/containers/sequences`.
- Integrates with C++20 comparison category machinery and the container relational operator surface.

## Risks
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.

## Test/Build Signals
- Expected result: normal libc++ `.pass.cpp` execution returns zero after all assertions hold.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Observed checks: 6 runtime `assert` checks, 3 compile-time `static_assert` checks.
