# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/random-generator-seed.cpp

## Purpose
This C++ test covers `bugprone-random-generator-seed` for `std::srand`, standard random-engine constructors, `seed()` member calls, field initialization, and disallowed seed-source types.

## Important APIs and Data Structures
Important stand-ins include `std::linear_congruential_engine`, `default_random_engine`, `mersenne_twister_engine`/`mt19937`, `subtract_with_carry_engine`/`ranlux24_base`, `discard_block_engine`/`ranlux24`, `independent_bits_engine`, `shuffle_order_engine`, and `random_device`. The option disallows `time_t` seed sources.

## Control Flow
The main function warns on constant seeds, const variable seeds, default construction/default `seed()`, and `time(&t)` seeds for every modeled engine. The good function uses runtime variable `n`, `std::random_device`, and unrelated class `A`. Struct `B` checks default member initialization and constructor initializer diagnostics, including a note for an implicitly default-seeded field.

## Dependencies
It depends on C++ template aliases for standard engines, constant evaluation, constructor/member-call matching, and option parsing for `DisallowedSeedTypes`.

## Integration Points
It integrates seed-source analysis across free functions, constructors, member calls, default arguments, in-class member initializers, and constructor initializer lists.

## Risks
Risks include missing implicit default seeds, warning on `random_device`-derived seeds, or diagnosing unrelated classes with `seed` methods.

## Test/Build Signals
Signals are warnings for constant/default/disallowed seeds across all modeled engines, no warnings for runtime or random-device seeds, and the expected field-initialization note in `B`.
