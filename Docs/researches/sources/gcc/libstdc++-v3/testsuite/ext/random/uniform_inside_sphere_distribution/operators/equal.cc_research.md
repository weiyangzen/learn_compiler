# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_inside_sphere_distribution/operators/equal.cc

## Purpose
This file verifies that two `uniform_inside_sphere_distribution<3>` objects with the same radius compare equal.

## Important APIs/Data Structures
It uses `__gnu_cxx::uniform_inside_sphere_distribution<3>`, `operator==`, and `VERIFY`.

## Control Flow
`test01` constructs `u` and `v` with radius `2.0` and verifies `u == v`.

## Dependencies
The test depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
It exercises the comparison operator relied on by parameter and serialization tests for this extension distribution.

## Risks
This is a minimal equality check; it does not test different radii, sampled-state effects, or dimension changes.

## Test/Build Signals
The file is a C++11 runtime test with `{ dg-require-cstdint "" }`.
