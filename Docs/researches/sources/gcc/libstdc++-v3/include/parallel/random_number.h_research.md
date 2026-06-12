# Research: sources/gcc/libstdc++-v3/include/parallel/random_number.h

## Purpose
This file supplies a lightweight random-number utility for the parallel subsystem, built on `std::tr1::mt19937` and tailored for integer ranges and bit extraction.

## Important APIs/Data Structures
- Class `_RandomNumber`.
- Fields:
  - `_M_mt`: TR1 Mersenne Twister engine.
  - `_M_supremum`, `_M_rand_sup`: bounds metadata.
  - reciprocal fields for fast scaling.
  - `__cache` and `__bits_left` for bit-buffered generation.
- Methods:
  - default constructor
  - seeded constructor
  - `operator()()` for full-range values
  - `operator()(uint64_t)` for bounded values
  - `__genrand_bits(int)` for bitwise sampling

## Control Flow
1. Constructors seed the engine and precompute scaling constants.
2. `operator()()` and `operator()(...)` draw from the engine and scale into the requested range.
3. `__genrand_bits` drains a local bit cache and refills it from the underlying engine when fewer than 32 bits remain.

## Dependencies
- `parallel/types.h` for fixed-width types used by the subsystem.
- `<tr1/random>` for `mt19937`.
- `<limits>` for engine-width calculations.
- The helper `__scale_down` is conditionally compiled to use either modulo or floating-point scaling.

## Integration Points
- Used by partitioning, quicksort, random shuffle, and work-stealing victim selection.
- Serves both high-level range sampling and low-level bit generation for power-of-two bucket selection.

## Risks
- Bounded scaling may differ depending on `_GLIBCXX_SCALE_DOWN_FPU`, so exact sequences can vary by configuration.
- TR1 dependency reflects older library layering; migrations to newer `<random>` interfaces would need compatibility care.
- Default seed `0` gives deterministic behavior, which is useful for repeatability but weak for unpredictability.

## Test/Build Signals
- Pure header logic with no OpenMP dependence.
- Builds require TR1 random support.
- Useful tests would verify bound adherence, bit extraction behavior across refill boundaries, and deterministic streams for fixed seeds.
