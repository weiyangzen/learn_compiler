# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_inside_sphere_distribution/cons/default.cc

## Purpose
This test confirms `uniform_inside_sphere_distribution` can be default-constructed across several dimensions and scalar types, and that its `param_type` is also implicitly default constructible.

## Important APIs/Data Structures
It instantiates `__gnu_cxx::uniform_inside_sphere_distribution<N, RealType>` for `N` in `{2,3,4,5}` and uses `__gnu_test::implicitly_default_constructible`.

## Control Flow
`test01` simply instantiates several distribution variants to prove the template surface compiles. `test02` uses the testsuite helper to check default constructibility of both the distribution and its `param_type`.

## Dependencies
The file includes `<ext/random>`, `<testsuite_hooks.h>`, and `<testsuite_common_types.h>`.

## Integration Points
It provides basic interface coverage for the libstdc++ extension distribution before the operator and generation tests exercise behavior.

## Risks
No radius value or generated vector is inspected here, so constructor regressions beyond type formation could slip through.

## Test/Build Signals
This file is a `{ dg-do run { target c++11 } }` test requiring `{ dg-require-cstdint "" }`.
