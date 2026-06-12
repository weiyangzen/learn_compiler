# Research: sources/llvm-project/libcxx/include/__random/is_seed_sequence.h

## Purpose
Defines an internal predicate for deciding whether a type can be treated as a seed sequence for a given random engine.

## Important APIs/Data Structures
The sole API is inline variable template `__is_seed_sequence_v<_Sseq, _Engine>`, true when `_Sseq` is not convertible to the engine result type and is not the engine type after cv removal.

## Control Flow
There is no runtime control flow. The expression is evaluated during template substitution for engine constructors and seed functions.

## Dependencies
Depends on type traits `is_convertible`, `is_same`, and `remove_cv`.

## Integration Points
Used by engine templates such as linear congruential, Mersenne Twister, discard-block, and independent-bits engines to constrain seed-sequence overloads.

## Risks
This is a lightweight approximation of seed-sequence eligibility; it filters overload ambiguity but does not validate that `_Sseq` actually has a conforming `generate` member until the overload body is instantiated.

## Test/Build Signals
Compile tests should verify overload selection for integers, engine objects, cv-qualified types, and real seed-sequence types.
