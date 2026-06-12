# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_on_sphere_distribution/cons/default.cc

## Purpose
This test checks that `uniform_on_sphere_distribution` and its `param_type` are available and default-constructible for several dimensions and floating-point types.

## Important APIs/Data Structures
It instantiates `__gnu_cxx::uniform_on_sphere_distribution<N, RealType>` for dimensions 2 through 5 and uses `__gnu_test::implicitly_default_constructible`.

## Control Flow
`test01` creates several distribution instances to prove the template interface forms correctly. `test02` validates implicit default construction for both the distribution and its parameter type.

## Dependencies
The file includes `<ext/random>` and `<testsuite_common_types.h>`.

## Integration Points
It provides baseline construction coverage for this extension distribution before equality, generation, and serialization tests run.

## Risks
The file does not inspect any default parameter values or sample outputs, so it mostly guards interface shape rather than behavior.

## Test/Build Signals
The source runs as `{ dg-do run { target c++11 } }` and requires `{ dg-require-cstdint "" }`.
