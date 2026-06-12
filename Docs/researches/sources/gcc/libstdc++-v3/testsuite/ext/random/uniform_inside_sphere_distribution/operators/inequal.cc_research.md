# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/uniform_inside_sphere_distribution/operators/inequal.cc

## Purpose
This test checks the negative comparison path for `uniform_inside_sphere_distribution`, confirming matching radii do not produce inequality.

## Important APIs/Data Structures
The main APIs are `__gnu_cxx::uniform_inside_sphere_distribution<3>`, `operator!=`, and `VERIFY`.

## Control Flow
`test01` constructs two radius-`4.0` distributions and verifies `!(u != v)`.

## Dependencies
It depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
The file complements the equality test and ensures the extension distribution follows the expected comparison contract.

## Risks
It does not check the true unequal case, so a broken implementation that always returns false here would still need the equality test to expose it.

## Test/Build Signals
This is a C++11 runtime test gated by `{ dg-require-cstdint "" }`.
