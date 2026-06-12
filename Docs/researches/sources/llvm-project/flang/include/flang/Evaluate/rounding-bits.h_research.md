# Research: sources/llvm-project/flang/include/flang/Evaluate/rounding-bits.h

## Purpose
This header defines `value::RoundingBits`, a helper used by `Real<>` to summarize bits lost during right shifts and decide whether floating-point results must be rounded.

## Important APIs/data structures
`RoundingBits` stores guard, round, and sticky booleans. It can be constructed directly or from a fraction plus right-shift count. Accessors expose the bits and `empty()` reports whether any lost information exists.

Mutation APIs include `Negate`, `ShiftLeft`, and `ShiftRight`. `MustRound` implements rounding decisions for `TiesToEven`, `ToZero`, `Down`, `Up`, and `TiesAwayFromZero`.

## Control flow
The fraction constructor samples the first lost bit as guard, second as round, and ORs all lower lost bits into sticky. `MustRound` combines the lost-bit summary with sign and current fraction parity.

## Dependencies
The header includes `target.h` for `Rounding` and common rounding modes.

## Integration points
`real.h` uses `RoundingBits` during normalization, integer-to-real conversion, real-format conversion, arithmetic, and scaling.

## Risks
Off-by-one errors in guard/round/sticky extraction directly affect numerical correctness. Directed rounding depends on `empty()` and sign, so negative and positive cases need separate coverage. `Negate` models lost-bit negation with carry behavior and is subtle.

## Test/build signals
Tests should construct rounding summaries across shift counts zero through beyond fraction width, verify all rounding modes with odd/even fractions, and cover `Negate`, `ShiftLeft`, and `ShiftRight` interactions used by real arithmetic.
