# Research: sources/llvm-project/libcxx/include/__cxx03/__random/independent_bits_engine.h

## Purpose
Implements `std::independent_bits_engine`, an engine adaptor that emits exactly `w` independent random bits of an unsigned result type by consuming one or more values from an underlying engine.

## Important APIs/Data Structures
Defines `independent_bits_engine<_Engine, __w, _UIntType>` with static range members `_Min`/`_Max`, constructors from engine, seed value, or seed sequence, `seed` overloads, `operator()`, `discard`, `base`, comparisons, and stream operators. Internal helpers compute the number of draws, masks, rejection thresholds, and safe left shifts.

## Control Flow
At compile time the class derives the underlying engine range, bit width per draw, draw count, split count, rejection cutoffs, and masks. `operator()` dispatches to a fast mask path when the underlying range wraps to zero, otherwise it repeatedly draws from the base engine, rejects values outside unbiased thresholds, shifts the accumulated result, and appends masked bits until `w` bits are filled.

## Dependencies
Includes seed-sequence detection, `log2`, type traits, move support, `cstddef`, and `limits`. It depends on `_Engine` exposing `result_type`, `_Min`, `_Max`, `min`, seeding, equality, stream operators, and callable generation.

## Integration Points
Used as a standard engine adaptor and mirrors `uniform_int_distribution` internal bit extraction logic. It composes with other engines and seed sequences through the libc++ `__is_seed_sequence` SFINAE guard.

## Risks
The template is sensitive to edge cases where shifts equal or exceed the result width, so the guarded `__lshift` overloads are important. Rejection thresholds must remain unbiased; changes to `_Rp`, `__n`, or masks can subtly alter generated sequences and break standard conformance.

## Test/Build Signals
Build tests should instantiate adaptors over LCG, Mersenne Twister, and narrow/full-range engines with different `w` values. Runtime signals include deterministic standard vectors, equality after serialization, `discard` equivalence to repeated generation, and rejection-path coverage.
