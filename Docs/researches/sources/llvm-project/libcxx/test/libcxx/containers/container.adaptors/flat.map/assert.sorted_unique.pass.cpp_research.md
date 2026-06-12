# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.map/assert.sorted_unique.pass.cpp

## Purpose
Checks debug hardening for `std::flat_map` APIs that accept `std::sorted_unique` input but receive unsorted or duplicate keys.

## Important APIs/Data Structures
Uses constructors from key/value containers, iterator ranges, initializer lists, allocator/comparator overloads, `insert(std::sorted_unique, ...)`, and `replace`.

## Control Flow
The test enumerates duplicate-key and unsorted-key inputs across overload families and expects `TEST_LIBCPP_ASSERT_FAILURE` for each.

## Dependencies
Includes `<flat_map>`, `<functional>`, `<initializer_list>`, `<memory>`, `<utility>`, `<vector>`, and `check_assertion.h`. Requires C++23, debug hardening, and Unix assertion support.

## Integration Points
Integrates flat_map sorted-unique tag preconditions with debug-mode validation.

## Risks
Large overload matrix is message-sensitive. It does not test all valid sorted-unique overloads here.

## Test/Build Signals
Every negative case must abort with `Either the key container is not sorted or it contains duplicates`.
