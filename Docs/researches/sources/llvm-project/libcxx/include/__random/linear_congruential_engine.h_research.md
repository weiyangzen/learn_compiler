# Research: sources/llvm-project/libcxx/include/__random/linear_congruential_engine.h

## Purpose
Implements `std::linear_congruential_engine` and predefined aliases `minstd_rand0` and `minstd_rand`.

## Important APIs/Data Structures
Defines algorithm selector enum `__lce_alg_type`, helper templates `__lce_alg_picker` and `__lce_ta`, class template `linear_congruential_engine<_UIntType, a, c, m>`, constants `multiplier`, `increment`, `modulus`, `default_seed`, state `__x_`, stream operators, and aliases.

## Control Flow
Compile-time helpers choose full multiply, partial modulo, Schrage, or promoted 128-bit arithmetic to compute the next state. Seeding normalizes zero according to increment/modulus rules. `operator()` updates and returns the state; `discard` loops.

## Dependencies
Depends on seed-sequence filtering, enable-if, unsigned type traits, integral constants, `<cstdint>`, and stream forward declarations.

## Integration Points
Provides base engines used by `default_random_engine`, `knuth_b`, and public `<random>`.

## Risks
Overflow-avoidance mode selection is subtle, especially on platforms without `__int128`. Seed-sequence seeding uses modulo arithmetic with special handling for zero modulus/increment cases.

## Test/Build Signals
Tests should cover predefined sequences for `minstd_rand0` and `minstd_rand`, custom parameter instantiations, seed-sequence paths, stream round trips, and no-`__int128` compile configurations.
