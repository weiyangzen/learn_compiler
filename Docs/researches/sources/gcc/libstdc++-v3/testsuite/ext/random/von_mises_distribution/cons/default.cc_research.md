# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/von_mises_distribution/cons/default.cc

## Purpose
This test checks the default constructor for `__gnu_cxx::von_mises_distribution` and verifies its default angular range and concentration parameters.

## Important APIs/Data Structures
It uses `__gnu_cxx::von_mises_distribution<>`, accessors `mu()`, `kappa()`, `min()`, `max()`, `__gnu_cxx::__math_constants<double>::__pi`, and `__gnu_test::implicitly_default_constructible`.

## Control Flow
`test01` default-constructs the distribution and verifies `mu == 0`, `kappa == 1`, and the output range is `[-pi, pi]`. `test02` checks that both the distribution and its `param_type` are implicitly default constructible.

## Dependencies
The file includes `<ext/random>`, `<testsuite_hooks.h>`, and `<testsuite_common_types.h>`.

## Integration Points
It establishes baseline interface and default-value behavior for the extension circular distribution before parameter and operator tests run.

## Risks
No samples are generated, so the test cannot detect problems in the actual von Mises sampling algorithm.

## Test/Build Signals
This is a `{ dg-do run { target c++11 } }` test requiring `{ dg-require-cstdint "" }`.
