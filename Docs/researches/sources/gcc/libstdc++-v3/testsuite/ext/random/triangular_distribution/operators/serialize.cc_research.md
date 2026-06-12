# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/triangular_distribution/operators/serialize.cc

## Purpose
This test verifies that streaming a `triangular_distribution` out and back in preserves its observable state.

## Important APIs/Data Structures
It uses `std::stringstream`, `__gnu_cxx::triangular_distribution<double>`, `std::minstd_rand0`, stream insertion/extraction operators, `operator()`, and `operator==`.

## Control Flow
`test01` constructs `u`, advances it once with a linear congruential engine, serializes it, deserializes into `v`, and verifies `u == v`.

## Dependencies
The source depends on `<ext/random>`, `<sstream>`, and `<testsuite_hooks.h>`.

## Integration Points
It checks that the distribution's streamed form is compatible with equality and with whatever internal state is changed by a sampling call.

## Risks
The test only performs a single round-trip and does not compare further samples, so subtle cached-state serialization bugs may be missed.

## Test/Build Signals
This file is marked `{ dg-do run { target c++11 } }` and requires `<cstdint>` support.
