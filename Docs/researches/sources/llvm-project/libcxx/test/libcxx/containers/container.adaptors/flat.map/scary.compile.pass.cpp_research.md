# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.map/scary.compile.pass.cpp

## Purpose
Verifies the absence of SCARY/N2913 iterator compatibility between `std::flat_map` and `std::flat_multimap`.

## Important APIs/Data Structures
Uses `std::is_convertible_v` on `M1::iterator`, `M2::iterator`, and corresponding const iterators.

## Control Flow
Function `test` aliases flat_map and flat_multimap with identical key/value types and statically asserts that iterators are not mutually convertible.

## Dependencies
Includes `<flat_map>`, `<type_traits>`, and `test_macros.h`; unsupported before C++23.

## Integration Points
Defines an intentional iterator type-separation boundary between related flat associative adaptors.

## Risks
If libc++ later intentionally implements SCARY iterator compatibility for these types, this test must change. It does not test runtime iterator behavior.

## Test/Build Signals
Compile-only negative `is_convertible_v` static assertions are the signal.
