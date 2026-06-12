# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/normal_mv_distribution/requirements/typedefs.cc

## Purpose
This compile-only file checks required nested typedefs for the multivariate normal distribution extension.

## Important APIs/Data Structures
- `__gnu_cxx::normal_mv_distribution<N, RealType>`
- `result_type`
- `param_type`

## Control Flow
A local alias names the distribution type and `test01()` references its required nested typedefs. Compilation fails if the public type contract regresses.

## Dependencies
- `ext/random`

## Integration Points
This is a lightweight concept-style API conformance check for the multivariate normal extension distribution.

## Risks
It validates only type presence, not runtime semantics.

## Test/Build Signals
Compile success is the relevant build signal. DejaGNU directives present include: { dg-do compile { target c++11 } }; { dg-require-cstdint "" }.
