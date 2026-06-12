# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/simd_fast_mersenne_twister_engine/operators/equal.cc

## Purpose
This test verifies that equality for the SFMT engine reports identical state for two default-constructed engines, including after both are advanced in lockstep.

## Important APIs/Data Structures
It uses `__gnu_cxx::sfmt19937`, `discard`, `operator==`, and the `VERIFY` test macro.

## Control Flow
`test01` default-constructs `u` and `v`, verifies `u == v`, discards 100 values from both engines, and verifies equality again.

## Dependencies
The source includes `<ext/random>` for the engine and `<testsuite_hooks.h>` for assertions.

## Integration Points
It validates the libstdc++ extension engine against the standard RandomNumberEngine-style equality contract.

## Risks
The file only checks synchronized advancement; it does not probe seeded engines, serialization interaction, or divergence after actual number generation.

## Test/Build Signals
This is a `{ dg-do run { target c++11 } }` test gated by `{ dg-require-cstdint "" }` and `{ dg-require-little-endian "" }`.
