# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/07_conf_hyperg/compile.cc

## Purpose
This compile-only test verifies that `conf_hyperg` declarations are available through `<tr1/cmath>` in `std::tr1`.

## Important APIs/Data Structures
- `std::tr1::conf_hyperg`
- `std::tr1::conf_hypergf`
- `std::tr1::conf_hypergl`
- Local scalars `af/cf/xf`, `ad/cd/xd`, and `al/cl/xl`

## Control Flow
- `test01` initializes one argument triple per floating-point type.
- It calls the generic and suffixed APIs without consuming the results.
- Compile success is the pass condition.

## Dependencies
- `<tr1/cmath>`

## Integration Points
- Confirms the primary C++ header exports the TR1 confluent hypergeometric API set.

## Risks
- No runtime semantics or precision checks.
- No mixed-type overload scenarios are exercised.

## Test/Build Signals
- `// { dg-do compile }` makes this a declaration-availability test only.
