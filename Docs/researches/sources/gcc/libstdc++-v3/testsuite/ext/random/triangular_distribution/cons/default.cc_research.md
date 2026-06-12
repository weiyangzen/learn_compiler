# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/triangular_distribution/cons/default.cc

## Purpose
This test checks the default constructor contract for `__gnu_cxx::triangular_distribution` and its nested `param_type`.

## Important APIs/Data Structures
It uses `__gnu_cxx::triangular_distribution<>`, accessors `a()`, `b()`, `c()`, `min()`, `max()`, and the testsuite helper `__gnu_test::implicitly_default_constructible`.

## Control Flow
`test01` default-constructs the distribution and verifies its default interval and mode values are `0.0`, `0.5`, and `1.0`. `test02` performs compile-time-style runtime checks that both the distribution and its `param_type` are implicitly default constructible.

## Dependencies
The source includes `<ext/random>`, `<testsuite_hooks.h>`, and `<testsuite_common_types.h>`.

## Integration Points
It validates extension distribution defaults against the generic random-distribution requirements used throughout the libstdc++ testsuite.

## Risks
This file does not sample generated values, so it cannot detect algorithmic or density-shape regressions.

## Test/Build Signals
The file runs as `{ dg-do run { target c++11 } }` and requires `<cstdint>` support via `{ dg-require-cstdint "" }`.
