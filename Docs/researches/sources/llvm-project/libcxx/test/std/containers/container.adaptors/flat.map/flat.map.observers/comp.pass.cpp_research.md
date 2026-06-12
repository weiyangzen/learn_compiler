# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.observers/comp.pass.cpp

## Purpose
Validates `flat_map::key_comp()` and `flat_map::value_comp()` return types, comparator behavior, and lifetime/copy behavior for stateful comparators.

## Important APIs/Data Structures
Key structures are `M::key_compare`, `M::value_compare`, `std::function` comparators, and pair-like values passed to `value_comp`. The file checks `ASSERT_SAME_TYPE`, boolean return type, and non-noexcept stateful comparison.

## Control Flow
The test covers default `std::less<int>`, runtime `std::function` greater-than, transparent `std::less<>`, and a stateful lambda comparing vector keys by index. The last block proves `value_comp()` stores its own comparator copy even after the map's comparator is reset to a null `std::function`.

## Dependencies
Depends on `<flat_map>`, `<functional>`, `<vector>`, type traits, utilities, assertions, and libc++ test macros.

## Integration Points
Integrates with observer APIs and comparison of the adaptor's exposed `value_type` view rather than raw key storage.

## Risks
A common implementation risk is returning a value comparator that references mutable map state rather than owning/copying the comparator. Another is incorrectly making `value_compare` identical to `key_compare`.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
