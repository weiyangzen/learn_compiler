# Research: sources/llvm-project/libcxx/include/__random/subtract_with_carry_engine.h

## Purpose
Implements `std::subtract_with_carry_engine`, a stateful random engine with lagged subtract-with-carry recurrence.

## Important APIs/Data Structures
The template parameters are unsigned result type, word size `__w`, short lag `__s`, and long lag `__r`. Public API includes characteristics, constructors, `seed`, `operator()`, `discard`, equality, and stream operators. State is ring buffer `__x_[__r]`, carry `__c_`, and index `__i_`.

## Control Flow
Integer seeding uses a `linear_congruential_engine` to fill `__x_`, masking each word to `_Max`, then sets carry based on the final word and index to zero. Seed-sequence seeding requests `__r * k` 32-bit words and combines them when needed. `operator()` subtracts the current long-lag word, current word, and carry modulo the word mask, updates carry, advances the ring index, and returns the new word.

## Dependencies
Uses algorithms `equal` and `min`, seed-sequence detection, `linear_congruential_engine`, type traits, `<cstdint>`, `<limits>`, and stream declarations.

## Integration Points
Provides the base for ranlux aliases and any direct standard engine use. Equality and serialization account for ring-buffer rotation so logical engine state can be compared and restored.

## Risks
Template static assertions guard parameter validity, but recurrence correctness is sensitive to carry logic and masking for full-width words. Stream extraction accepts raw state values without range validation. Equality has complex ring alignment logic where off-by-one mistakes would break reproducibility comparisons.

## Test/Build Signals
Tests should verify static invalid-parameter rejection, known output sequences, default seed behavior including zero seed remapping, seed-sequence seeding, discard equivalence, equality across rotated internal states, and stream round trips.
