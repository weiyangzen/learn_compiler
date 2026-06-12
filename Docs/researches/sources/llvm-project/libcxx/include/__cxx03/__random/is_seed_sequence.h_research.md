# Research: sources/llvm-project/libcxx/include/__cxx03/__random/is_seed_sequence.h

## Purpose
Provides the internal trait that decides whether a type qualifies as a seed sequence for a particular random engine constructor or `seed` overload.

## Important APIs/Data Structures
Defines `template <class _Sseq, class _Engine> struct __is_seed_sequence`. Its `value` is true when the cv-stripped seed sequence type is not the engine itself and is not convertible to the engine result type.

## Control Flow
The trait is purely compile-time. It combines `remove_cv`, `is_same`, and `is_convertible` to prevent ambiguous overloads between engine copy/value constructors, integral seed constructors, and seed-sequence constructors.

## Dependencies
Includes `is_convertible`, `is_same`, and `remove_cv` type traits plus `__config` namespace macros.

## Integration Points
Used by random engines and adaptors such as linear congruential, Mersenne Twister, subtract-with-carry, shuffle-order, and independent-bits engines to enable seed-sequence overloads only when appropriate.

## Risks
This is an overload-resolution guard, so regressions appear as ambiguous constructors, wrong overload selection, or accidental acceptance of engine/result-type values as seed sequences. Because it intentionally models standard constraints, small trait changes can ripple through many random headers.

## Test/Build Signals
Compile-only tests should cover seed sequence objects, cv-qualified seed sequences, engine objects, and values convertible to engine result type. Negative tests for ambiguous or disabled overloads are the main build signal.
