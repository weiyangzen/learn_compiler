# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.multimap/flat.multimap.capacity/empty.pass.cpp

## Purpose
Validates flat_multimap capacity observer `[[nodiscard]] bool empty() const noexcept` for empty-state observation before insertion, after duplicate-key insertion, and after clear.

## Important APIs/Data Structures
Main API is `[[nodiscard]] bool empty() const noexcept`; the templated map type is `std::flat_multimap<Key, Value, std::less<int>, KeyContainer, ValueContainer>` or equivalent.

## Control Flow
The templated test constructs an empty map, assigns duplicate-key contents, and clears it. It asserts the exact return type, `noexcept`, and expected values, then the top-level matrix repeats with vector, deque outside constexpr, `MinSequenceContainer`, and min-allocator containers.

## Dependencies
Depends on `<flat_map>` for `std::flat_multimap`, libc++ test macros, standard containers, allocator test utilities, and `MinSequenceContainer`/`min_allocator` where the test matrix requires alternate storage.

## Integration Points
Exercises `std::flat_multimap`'s public API over its split key/value storage while preserving equivalent-key groups. Capacity functions must reflect the number of key/value pairs, not the number of distinct keys.

## Risks
Risks include counting distinct keys instead of entries, forgetting that flat_multimap permits duplicate keys, or losing `noexcept`/`size_t` return guarantees.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
