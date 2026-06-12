# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_inside_sphere_distribution/cons/parms.cc

## Purpose
This runtime test checks radius-based construction and `param_type` handling for `uniform_inside_sphere_distribution`.

## Important APIs/Data Structures
It uses `__gnu_cxx::uniform_inside_sphere_distribution<2>` and `<3>`, the `radius()` accessor, nested `param_type`, `param()`, and parameter comparison operators.

## Control Flow
`test01` builds 2D and 3D distributions with explicit radii and verifies `radius()`. `test02` constructs a `param_type`, builds a distribution from it, and verifies parameter equality and non-equality against the default parameter set.

## Dependencies
The source includes `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
It validates the parameter-object API used by the matching equality and serialization tests for this distribution family.

## Risks
The file checks stored radius only, not whether samples actually lie inside the sphere. Its header comment also mentions `logistic_distribution`, which suggests stale commentary and a small maintenance hazard.

## Test/Build Signals
The test executes under `{ dg-do run { target c++11 } }` with `{ dg-require-cstdint "" }`.
