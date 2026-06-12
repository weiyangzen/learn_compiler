# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/simd_fast_mersenne_twister_engine/operators/inequal.cc

## Purpose
This runtime test checks that `operator!=` for the SFMT engine is the logical inverse of equality and detects diverged engine state.

## Important APIs/Data Structures
The core API under test is `__gnu_cxx::sfmt19937`, along with `discard`, `operator!=`, and `VERIFY`.

## Control Flow
`test01` first confirms two default engines are not unequal, advances both by 100 steps and confirms that remains true, then advances only `v` by one more step and verifies `u != v`.

## Dependencies
It depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
The test covers libstdc++'s comparison operators for extension random engines and complements the equality and serialization tests in the same directory.

## Risks
It does not validate cross-type comparisons, seed-based divergence, or any statistical properties; it only checks basic state comparison behavior.

## Test/Build Signals
The file is marked `{ dg-do run { target c++11 } }` and requires both fixed-width integers and little-endian execution support.
