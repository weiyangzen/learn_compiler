# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/triangular_distribution/operators/equal.cc

## Purpose
This file checks that equality for `triangular_distribution` is based on parameter/state identity and distinguishes non-default parameters from default ones.

## Important APIs/Data Structures
It uses `__gnu_cxx::triangular_distribution<double>`, `operator==`, and `VERIFY`.

## Control Flow
`test01` creates one customized distribution and two default distributions, then verifies the defaults compare equal while the customized instance does not compare equal to a default one.

## Dependencies
The source includes `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
It validates the comparison operator expected by generic random-distribution tests and stream round-trip checks.

## Risks
The test does not examine equality after sampling or after `param()` mutation, so hidden cached-state issues would go unnoticed.

## Test/Build Signals
This file is executed as `{ dg-do run { target c++11 } }` with `{ dg-require-cstdint "" }`.
