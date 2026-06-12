# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/hypergeometric_distribution/cons/default.cc

## Purpose
This file validates constructor behavior for `__gnu_cxx::hypergeometric_distribution`. It focuses on default or explicit parameter initialization and the public `min()`/`max()` range contract exposed by the distribution.

## Important APIs/Data Structures
- `__gnu_cxx::hypergeometric_distribution`
- `param_type`
- `min()`
- `max()`
- `__gnu_test::implicitly_default_constructible`

## Control Flow
The file defines one or more `test0N()` helpers that construct the distribution, inspect accessor values with `VERIFY`, and sometimes probe default-constructibility traits. Default `total population` is verified as `1`. Default `success states` is verified as `1`. Default `draw count` is verified as `1`.

## Dependencies
- `ext/random`
- `testsuite_hooks.h`
- `testsuite_common_types.h`

## Integration Points
This integrates with libstdc++ extension-random coverage by pinning the public constructor surface for the hypergeometric distribution extension distribution.

## Risks
These constructor tests do not sample output values, so they will not detect algorithmic distribution errors as long as accessor state remains plausible.

## Test/Build Signals
Most `cons/` files are runtime C++11 tests. Success requires compilation under the requested mode and all `VERIFY` checks passing. DejaGNU directives present include: { dg-do run { target c++11 } }; { dg-require-cstdint "" }.
