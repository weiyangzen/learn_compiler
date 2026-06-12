# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/default_accessor/element_type.verify.cpp

## Purpose
Negative compile test ensuring `std::default_accessor<ElementType>` rejects invalid element types such as abstract classes or array types.

## Important APIs/Data Structures
`std::default_accessor`, mdspan accessor aliases, `access`, `offset`, constructors/conversions, `std::is_constructible_v`, concepts/type traits, and `ASSERT_NOEXCEPT` where present.

## Control Flow
The file instantiates invalid default_accessor forms and relies on verify-style expected diagnostics rather than a `main` function.

## Dependencies
Includes `mdspan`. Local dependencies include `MinimalElementType.h` where restricted element behavior is needed and `test_macros.h` for libc++ assertion macros.

## Integration Points
Runs as part of libc++ mdspan accessor conformance coverage; lit `UNSUPPORTED` lines gate the tests to the standard modes where the accessor exists.

## Risks
Accessor tests are mostly compile-time and pointer-identity based; future changes should preserve cv/base-derived negative cases and constexpr evaluation so constraints are not accidentally weakened.

## Test/Build Signals
Test/build signals: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`; 0 assertion-like checks; helper symbols observed: `AbstractClass`, `method`, `not_abstract_class`, `not_array_type`.
