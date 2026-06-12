# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/triangular_distribution/requirements/typedefs.cc

## Purpose
This compile test checks that `triangular_distribution<double>` exposes the required nested typedefs.

## Important APIs/Data Structures
The file names `test_type::result_type` and `test_type::param_type` from `__gnu_cxx::triangular_distribution<double>`.

## Control Flow
`test01` introduces the typedefs without executing any runtime logic; successful compilation confirms the nested names exist and are accessible.

## Dependencies
It depends only on `<ext/random>`.

## Integration Points
This is a minimal interface-completeness check for code that uses generic distribution traits and parameter objects.

## Risks
Because the typedefs are not compared against expected concrete types, the test only detects missing declarations, not wrong aliases.

## Test/Build Signals
The file is compile-only under C++11 and requires `<cstdint>` support.
