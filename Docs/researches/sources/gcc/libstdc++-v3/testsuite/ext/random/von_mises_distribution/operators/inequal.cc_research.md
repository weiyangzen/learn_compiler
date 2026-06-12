# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/von_mises_distribution/operators/inequal.cc

## Purpose
This runtime test confirms `operator!=` distinguishes a customized `von_mises_distribution` from the default state while treating identical defaults as equal.

## Important APIs/Data Structures
It uses `__gnu_cxx::von_mises_distribution<double>`, `operator!=`, and `VERIFY`.

## Control Flow
`test01` builds `u(1.5, 3.0)` and default `v` and `w`, verifies `u != v`, and verifies `!(v != w)`.

## Dependencies
The source depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
It complements the equality test and checks the second half of the comparison interface for the extension distribution.

## Risks
Like the paired equality test, it does not cover post-sampling behavior or edge parameter values.

## Test/Build Signals
The file is a `{ dg-do run { target c++11 } }` test with `{ dg-require-cstdint "" }`.
