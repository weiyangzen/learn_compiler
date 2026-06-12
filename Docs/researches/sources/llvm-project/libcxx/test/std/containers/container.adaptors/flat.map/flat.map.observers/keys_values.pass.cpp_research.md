# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.observers/keys_values.pass.cpp

## Purpose
Checks the `keys()` and `values()` observers for const reference return type, `noexcept`, and alignment with sorted key order.

## Important APIs/Data Structures
Important APIs are `const key_container_type& keys() const noexcept` and `const mapped_container_type& values() const noexcept`. The data structures are vector/deque/minimal key containers and matching mapped containers.

## Control Flow
Each templated test constructs an unsorted initializer-list map, binds observer results with `std::same_as<const Container&>`, asserts `noexcept`, and verifies keys are sorted while values retain the values paired with sorted keys.

## Dependencies
Depends on `<flat_map>`, ranges/algorithm helpers, `MinSequenceContainer`, `test_allocator`, `min_allocator`, and `test_macros.h`.

## Integration Points
These observers expose the adaptor's two-container storage and are used by constructor, CTAD, and invariant tests elsewhere in this directory.

## Risks
Risks include returning by value, losing constness, throwing from observers, or desynchronizing values from sorted keys after construction.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
