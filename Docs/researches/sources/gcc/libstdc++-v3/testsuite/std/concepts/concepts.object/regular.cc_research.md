# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.object/regular.cc

## Purpose
Checks `std::regular`, especially its dependence on default construction and equality comparability.

## Important APIs/Data Structures
The tested API is `std::regular`; local types `HasEq` and `HasEqNeq` are important because they probe whether equality support is inferred from `==` alone or also depends on three-way-comparison support.

## Control Flow
The file asserts obvious positive and negative cases first, then uses custom structs to test how equality requirements interact with implementation feature availability.

## Dependencies
It depends only on `<concepts>` and optionally the `__cpp_impl_three_way_comparison` macro.

## Integration Points
This is one of the top-level object concept checks composed from semiregularity and equality semantics.

## Risks
The expected result for `HasEq` changes with compiler feature support, so this file is intentionally sensitive to language-mode capabilities.

## Test/Build Signals
Compile success with all `static_assert`s satisfied is the full signal.
