# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/triangular_distribution/operators/inequal.cc

## Purpose
This test confirms `operator!=` for `triangular_distribution` reports a difference for distinct parameter sets and collapses to false for matching defaults.

## Important APIs/Data Structures
The important APIs are `__gnu_cxx::triangular_distribution<double>`, `operator!=`, and `VERIFY`.

## Control Flow
`test01` constructs `u` with explicit parameters and `v` and `w` with defaults, verifies `u != v`, and verifies `v != w` is false.

## Dependencies
It depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
The file complements the equality test and ensures the extension distribution supports the standard comparison pair consistently.

## Risks
Like the equality test, it does not observe generation state, numerical stability, or behavior after serialization.

## Test/Build Signals
The source is a C++11 runtime test requiring `{ dg-require-cstdint "" }`.
