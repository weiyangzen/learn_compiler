# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.multimap/assert.input_range.pass.cpp

## Purpose
Checks hardening assertions for `std::flat_multimap` construction/replacement when key and mapped containers have different sizes.

## Important APIs/Data Structures
Uses `std::flat_multimap<int,int>` with initializer-list/vector key and value containers, comparator, allocator, and `replace`.

## Control Flow
Each negative lambda supplies three keys and one mapped value through a different overload and expects a size-mismatch assertion.

## Dependencies
Includes `<flat_map>`, `<functional>`, `<memory>`, `<vector>`, and `check_assertion.h`. Requires C++23, Unix headers, and hardening mode not none.

## Integration Points
Covers the parallel-container size invariant for flat_multimap.

## Risks
No positive equal-size case is included. Diagnostic text and hardening availability are part of the test contract.

## Test/Build Signals
Runtime signal is assertion failure with `flat_multimap keys and mapped containers have different size`.
