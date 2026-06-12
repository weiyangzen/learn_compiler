# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.map/assert.input_range.pass.cpp

## Purpose
Checks hardening assertions for `std::flat_map` construction/replacement when key and mapped containers have different sizes.

## Important APIs/Data Structures
Uses `std::flat_map<int,int>`, initializer-list/vector key and value containers, `std::less<int>`, `std::allocator<int>`, and `replace`.

## Control Flow
Each lambda constructs or replaces a flat_map with three keys but one mapped value and is wrapped in `TEST_LIBCPP_ASSERT_FAILURE` expecting the size-mismatch message.

## Dependencies
Includes `<flat_map>`, `<functional>`, `<memory>`, `<vector>`, and `check_assertion.h`. Requires C++23, Unix headers, and hardening mode not none.

## Integration Points
Covers the flat_map precondition that parallel key and mapped containers remain length-synchronized.

## Risks
The test does not include a positive equal-size case. Assertion availability and message text are hardening-mode sensitive.

## Test/Build Signals
Runtime assertion failures must report `flat_map keys and mapped containers have different size`.
