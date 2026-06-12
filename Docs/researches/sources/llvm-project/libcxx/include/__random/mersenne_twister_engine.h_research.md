# Research: sources/llvm-project/libcxx/include/__random/mersenne_twister_engine.h

## Purpose
Implements `std::mersenne_twister_engine` and predefined aliases `mt19937` and `mt19937_64`.

## Important APIs/Data Structures
Defines class template `mersenne_twister_engine` parameterized by word size, state size, shift/mask/tempering constants, state array `__x_[n]`, index `__i_`, seed constructors, `operator()`, `discard`, equality, stream operators, and predefined aliases.

## Control Flow
Seeding initializes the state from a scalar recurrence or seed sequence. `operator()` forms the twisted value from adjacent state words, updates the state slot, advances the circular index, applies tempering shifts/masks, and returns the tempered result. Equality compares circular state equivalence, not only raw array layout.

## Dependencies
Depends on `equal`, `min`, seed-sequence filtering, enable-if, `<cstdint>`, `<limits>`, `size_t`, and stream forward declarations.

## Integration Points
Exposed through public `<random>` as the main standard Mersenne Twister engines and used by many random tests as deterministic URNGs.

## Risks
Template static assertions protect parameter validity, but bit-shift helpers and mask calculations are sensitive to word-size edge cases. Stream extraction resets index to zero after loading serialized state.

## Test/Build Signals
Tests should cover standard sequence values for `mt19937` and `mt19937_64`, scalar and seed-sequence seeding, circular-state equality, stream round trips, discard behavior, and invalid parameter compile failures.
