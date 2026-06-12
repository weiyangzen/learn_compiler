# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.pois/rand.dist.pois.extreme/io.pass.cpp

## Purpose
Checks stream insertion and extraction for `std::extreme_value_distribution`, ensuring serialized distribution state can be round-tripped through standard streams. Source comments target: template<class RealType = double> class extreme_value_distribution template <class CharT, class Traits, class RealType> Directives: UNSUPPORTED: no-localization

## Important APIs/Data Structures
Primary APIs and symbols: `std::extreme_value_distribution`, `operator<<`, `operator>>`. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
`main` walks through 1 scoped scenario block(s), constructing local fixtures and checking them immediately. The pass/fail signal is assertion-driven with 1 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `sstream`, `cassert`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for Poisson-related distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::extreme_value_distribution`.

## Risks
I/O round-tripping depends on stable textual formatting and locale-independent parsing expectations.

## Test/Build Signals
has an `UNSUPPORTED` directive; runtime success is no assertion failure and `main` returning `0`.
