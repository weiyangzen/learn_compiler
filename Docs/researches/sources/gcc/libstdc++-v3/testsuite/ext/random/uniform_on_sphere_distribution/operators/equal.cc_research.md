# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_on_sphere_distribution/operators/equal.cc

## Purpose
This test verifies that two default-constructed `uniform_on_sphere_distribution<3>` instances compare equal.

## Important APIs/Data Structures
It uses `__gnu_cxx::uniform_on_sphere_distribution<3>`, `operator==`, and `VERIFY`.

## Control Flow
`test01` creates `u` and `v` and immediately checks `u == v`.

## Dependencies
It depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
The file supplies the simplest comparison coverage for this extension distribution and supports confidence in stream round-trip comparisons.

## Risks
No non-default parameters or post-generation state are exercised, so equality bugs outside the default state can remain hidden.

## Test/Build Signals
This is a `{ dg-do run { target c++11 } }` test requiring `<cstdint>`.
