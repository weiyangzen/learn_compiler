# Research: sources/llvm-project/libcxx/include/__cxx03/__random/subtract_with_carry_engine.h

## Purpose
Implements `std::subtract_with_carry_engine`, the base engine behind standard ranlux base generators.

## Important APIs/Data Structures
Defines `subtract_with_carry_engine<_UIntType, w, s, r>` with characteristic constants, constructors, seed overloads, `operator()`, `discard`, equality, and stream operators. State is a circular array of `r` words, carry bit, and current index.

## Control Flow
Integer seeding uses a linear congruential engine with multiplier `40014` and modulus `2147483563` to fill state words, combining one or two 32-bit draws depending on `w`. Seed-sequence paths fill state from generated words. `operator()` subtracts the current long-lag word and carry from the short-lag word, masks to `w` bits, computes the next carry, advances the circular index, and returns the new word.

## Dependencies
Includes `equal`, `min`, seed-sequence detection, `linear_congruential_engine.h`, `cstddef`, `cstdint`, `iosfwd`, and `limits`.

## Integration Points
Used by `ranlux24_base` and `ranlux48_base`, and can be adapted by `discard_block_engine`. It follows standard engine serialization with state emitted in logical generation order plus carry.

## Risks
Circular-state equality and serialization are subtle because two equivalent states may have different physical indexes. Carry computation at zero and word masks are core correctness points. Seed zero remapping to default seed must be preserved.

## Test/Build Signals
Known ranlux base vectors, seed value and seed sequence paths, equality across rotated internal indices, stream round trips, `discard`, and compile-time parameter validation should be covered.
