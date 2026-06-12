# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/ctor_shape.cc

## Purpose
Tests `extents` construction from shape containers such as `std::array` and `std::span`.

## Important APIs/Data Structures
Exercises both “all extents supplied” and “only dynamic extents supplied” forms, plus constructibility and convertibility rules that depend on the shape length.

## Control Flow
The file splits behavior into `all_extents` and `only_dynamic_extents` namespaces, each running common shape cases and verifying the resulting extents or dynamic-slot population.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>.

## Integration Points
It is the low-level counterpart to mdspan constructor tests that accept arrays and spans as shapes.

## Risks
Coverage is centered on array/span shapes and representative conversion cases; other range-like sources are handled elsewhere in the submdspan and from-range tests.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
