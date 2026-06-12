# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/swap_free.pass.cpp

## Purpose
Tests friend ADL `swap(flat_map&, flat_map&)` for empty/non-empty map combinations and verifies the conditional `noexcept` contract.

## Important APIs/Data Structures
Defines a small concept (`NoExceptAdlSwap` or `NoExceptMemberSwap`) and applies it to vector-backed maps and throwing-container maps. The runtime data structure is `std::flat_map<Key, Value, Compare, KeyContainer, ValueContainer>` plus pair arrays used to build expected states.

## Control Flow
The templated test runs four cases: empty/empty, empty/non-empty, non-empty/empty, and non-empty/non-empty. Each saves copies, swaps, and asserts the two maps exchanged complete contents. The top-level test repeats for vector, deque outside constexpr, `MinSequenceContainer`, and min-allocator vectors.

## Dependencies
Depends on `<flat_map>`, libc++ test macros, custom sequence containers such as `MinSequenceContainer`, allocator probes such as `min_allocator` or `test_allocator`, and flat-map helpers where transparent comparators or exception containers are needed. It also includes `MoveOnly.h` even though the runtime matrix mainly uses copyable numeric pairs.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix. This file guards consistency between public swap behavior and the two-container representation.

## Risks
Potential regressions include swapping only keys or only values, dropping comparator/allocation state, or incorrect `noexcept` propagation from underlying containers.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
