# Research: sources/gcc/libstdc++-v3/testsuite/18_support/byte/requirements.cc

## Purpose
This compile-only test verifies the basic type and feature-test-macro requirements for `std::byte`.

## Important APIs/Data Structures
Important checks are the `__cpp_lib_byte` macro value, `sizeof(std::byte)`, `alignof(std::byte)`, and the underlying-type compatibility check using `__underlying_type(std::byte)`.

## Control Flow
Compilation first checks the feature-test macro with `#error`, then validates size/alignment and underlying-type assumptions with `static_assert`-style constructs.

## Dependencies
Dependencies are `<cstddef>` and C++17 compilation mode with PCH disabled.

## Integration Points
It enforces the public contract that `std::byte` is an enum-like byte-sized type with the standardized feature-test macro.

## Risks
It covers type properties, not operator semantics; those are handled in sibling tests.

## Test/Build Signals
Compile-only signal: // { dg-do compile { target c++17 } }; // { dg-add-options no_pch }. Embedded checks: #error "Feature-test macro for byte missing"; #error "Feature-test macro for byte has wrong value"; static_assert( sizeof(std::byte) == sizeof(unsigned char) );; static_assert( alignof(std::byte) == alignof(unsigned char) )
