# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_on_sphere_distribution/operators/inequal.cc

## Purpose
This test checks that two default `uniform_on_sphere_distribution<3>` objects are not reported as unequal.

## Important APIs/Data Structures
It uses `__gnu_cxx::uniform_on_sphere_distribution<3>`, `operator!=`, and `VERIFY`.

## Control Flow
`test01` constructs `u` and `v` and verifies `!(u != v)`.

## Dependencies
The source depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
It complements the equality test and confirms the distribution exposes the expected comparison pair.

## Risks
There is no positive inequality case, so this file alone cannot detect an implementation that always returns false.

## Test/Build Signals
This is a C++11 runtime test requiring `{ dg-require-cstdint "" }`.
