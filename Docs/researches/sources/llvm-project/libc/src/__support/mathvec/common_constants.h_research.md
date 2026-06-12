# Research: sources/llvm-project/libc/src/__support/mathvec/common_constants.h

## Purpose
stores the SIMD exponential lookup mantissas for `2^(i/64)` used by math vector exp implementations.

## Important APIs/Data Structures
`mathvec::EXP_MANTISSA[64]` is the exported constexpr table of double mantissa bits for indexes `0..63`.

- Visible symbols detected in this file: `EXP_MANTISSA`.

## Control Flow
There is no runtime control flow; callers index the table to synthesize the mantissa component of a base-2 exponent during vector exp reconstruction.

## Dependencies
The header relies on `LIBC_INLINE_VAR`/config being available through the including target and stores plain `uint64_t` constants in the libc namespace.

## Integration Points
`expf_utils.h` gathers from this table to build per-lane double scale factors for `mathvec::expf`.

## Risks
Any table corruption directly biases all vector exp outputs; the table also assumes the caller combines mantissas with exponent bits in IEEE double layout.

## Test/Build Signals
Signals include vector exp accuracy tests, table-size compile checks, and cross-target builds where `uint64_t`/double bit layouts are expected.
