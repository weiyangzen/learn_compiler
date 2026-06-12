# Research: sources/gcc/libstdc++-v3/testsuite/18_support/comparisons/algorithms/strong_order_floats.cc

## Purpose
This compile-time test covers `strong_order_floats.cc` behavior for the C++20 comparison algorithms and ordering helpers in `<compare>`.

## Important APIs/Data Structures
The file exercises comparison algorithm APIs from `<compare>` through local constexpr/static assertion scaffolding. Local symbols include: The file is mostly declarative and does not define notable local functions.

## Control Flow
The test is primarily compile-time: it instantiates the targeted comparison algorithm/category combinations and validates result types or values using `static_assert` and constraints.

## Dependencies
Dependencies are `<compare>` and C++20 compilation mode.

## Integration Points
It contributes focused coverage for the comparison-algorithm layer that sits on top of the ordering category types.

## Risks
These tests are precise for type/value conformance but do not explore runtime algorithm performance or every user-defined comparison edge case.

## Test/Build Signals
Compile-only signal: No dg directives are present; the file is exercised through normal build/link usage.
