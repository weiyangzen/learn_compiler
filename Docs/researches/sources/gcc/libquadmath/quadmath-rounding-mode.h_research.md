# Research: sources/gcc/libquadmath/quadmath-rounding-mode.h

## Purpose
Provides tiny inline helpers for querying the active floating-point rounding mode and deciding whether a conversion should round away from the current truncated value.

## Important APIs/data structures
- `static inline int get_rounding_mode(void)`
- `static inline bool round_away(bool negative, bool last_digit_odd, bool half_bit, bool more_bits, int mode)`

## Control flow
- `get_rounding_mode` returns `fegetround()` when usable `fenv.h` support exists, otherwise returns `0`.
- `round_away` interprets the sign of the value plus tie/non-tie state:
  - downward rounds negative nonexact values away,
  - nearest uses ties-to-even via `last_digit_odd`,
  - toward-zero never rounds away,
  - upward rounds positive nonexact values away.

## Dependencies
- `stdbool.h`
- Optional `fenv.h` and standard `FE_*` mode macros

## Integration points
- Used by both formatting paths (`printf_fp.c`, `printf_fphex.c`) and the string parser (`strtod_l.c`).
- Centralizes the policy so all conversion code agrees on ties and directed rounding.

## Risks
- Behavior degrades to a default falsey mode when `fenv` support is absent; callers compile, but exact standards behavior may not hold.
- The tie-handling contract depends on callers providing correct `half_bit` and `more_bits` signals.

## Test/build signals
- Should be exercised under all supported rounding modes, especially ties and subnormal boundaries.
- Conditional compilation around `HAVE_FENV_H` and `FE_*` definitions is the main build-time signal.
