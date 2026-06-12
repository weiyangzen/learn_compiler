# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/replace.pass.cpp

## Purpose
Tests `flat_map::replace(key_container_type&&, mapped_container_type&&)` as the low-level operation that swaps in separate key and mapped containers.

## Important APIs/Data Structures
Defines `CanReplace` to require rvalue key and mapped containers only. The main API under test is `replace(std::move(new_keys), std::move(new_values))`, followed by observation through `keys()`, `values()`, and `size()`.

## Control Flow
For each container pairing, a map is built from old keys/values, replacement containers are moved in, and the new storage is compared against saved expected copies. A runtime-only exception block uses `ThrowOnMoveContainer` for mapped storage and verifies libc++ clears the map while restoring invariants.

## Dependencies
Depends on `<flat_map>`, libc++ test macros, custom sequence containers such as `MinSequenceContainer`, allocator probes such as `min_allocator` or `test_allocator`, and flat-map helpers where transparent comparators or exception containers are needed.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix. `replace` is especially tied to the adaptor's internal invariant that key and value containers have matching sizes and sorted unique keys.

## Risks
Risks include accepting lvalue containers despite the standard signature, failing to move both containers consistently, or leaving mismatched key/value sizes after a throwing replacement.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
