# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/von_mises_distribution/requirements/typedefs.cc

## Purpose
This file checks that `von_mises_distribution<double>` exposes the nested typedefs required by generic distribution code.

## Important APIs/Data Structures
It names `test_type::result_type` and `test_type::param_type` from `__gnu_cxx::von_mises_distribution<double>`.

## Control Flow
`test01` introduces the typedefs and relies on compilation success as the assertion.

## Dependencies
The file depends only on `<ext/random>`.

## Integration Points
It is a lightweight interface-compatibility check for code that interacts with distributions through nested type aliases.

## Risks
The file does not verify the exact aliased types, so only missing or inaccessible typedefs are caught.

## Test/Build Signals
This is a compile-only C++11 test requiring `{ dg-require-cstdint "" }`.
