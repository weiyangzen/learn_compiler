# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/accessors/generic.cc

## Purpose
Exercises the accessor policy layer used by `mdspan`, with trait checks for `std::default_accessor` and conditional coverage for `std::aligned_accessor`.

## Important APIs/Data Structures
Touches converting accessor constructors, `access`, `offset`, alignment-sensitive storage, and trait probes such as trivial copyability, copyability, and noexcept move/swap.

## Control Flow
The file first drives a compile-time conversion matrix across cv-qualification and element-type changes, then `main` runs runtime and constexpr checks that `access` and `offset` return the expected elements and pointers.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>.

## Integration Points
It protects the policy side of `mdspan`: later view tests assume these accessor conversions and pointer computations are correct, especially when custom accessors are introduced.

## Risks
Coverage is intentionally focused on contiguous array-backed handles; unusual pointer-like handles or misalignment failures are left to other tests and implementation assertions.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
