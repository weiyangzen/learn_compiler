# Research: sources/llvm-project/libcxx/test/std/containers/sequences/deque/compare.three_way.pass.cpp

## Purpose
This file is a libc++ runtime and/or constexpr conformance test for three-way comparison semantics. It focuses on compare.three way behavior for `std::deque` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<deque>`; `template<class T, class Allocator>`.

## Important APIs/Data Structures
- <deque>
- template<class T, class Allocator>
- synth-three-way-result<T> operator<=>(const deque<T, Allocator>& x,
- const deque<T, Allocator>& y);
- `std::deque` is not constexpr, so no `static_assert` test here.
- Primary container under test: `std::deque`.
- Local named helpers/types include `T`, `Allocator`.

## Control Flow
- `main` invokes local helper tests, constructs representative containers, mutates or observes them, and uses assertions to validate the specified contract.
- Shared range-constructor/range-modifier harnesses validate contents, constraints, and libc++ invariants for the deque specialization.
- Local helpers/data types in play: `T`, `Allocator`.

## Dependencies
- Standard/library headers: `<cassert>`, `<deque>`.
- libc++ test-support headers: `"test_container_comparisons.h"`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::deque` under `test/std/containers/sequences`.
- Integrates with C++20 comparison category machinery and the container relational operator surface.

## Risks
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.

## Test/Build Signals
- Expected result: normal libc++ `.pass.cpp` execution returns zero after all assertions hold.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Observed checks: 1 runtime `assert` checks.
