# Research: sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/strategy/grisu.rs

## Purpose
This file implements the Grisu3-family fast path for float-to-decimal conversion. It uses normalized DIY floating-point arithmetic plus cached powers of ten to generate shortest or exact digits quickly, and explicitly rejects cases it cannot certify so Dragon can finish them.

## Important APIs/Data Structures
- Constants:
  - `ALPHA = -60`, `GAMMA = -32` define the cached-power exponent window.
  - `CACHED_POW10`, `CACHED_POW10_FIRST_E`, `CACHED_POW10_LAST_E`.
- Helpers:
  - `cached_power(alpha, gamma) -> (i16, Fp)`
  - `max_pow10_no_more_than(x: u32) -> (u8, u32)`
- Main algorithms:
  - `format_shortest_opt(...) -> Option<(&[u8], i16)>`
  - `format_shortest(...) -> (&[u8], i16)` with Dragon fallback
  - `format_exact_opt(...) -> Option<(&[u8], i16)>`
  - `format_exact(...) -> (&[u8], i16)` with Dragon fallback
- Internal nested helpers:
  - `round_and_weed` in shortest mode
  - `possibly_round` in exact mode
- Core numeric type is `crate::num::diy_float::Fp`.

## Control Flow
- Both optional entry points normalize the decoded binary float into `Fp`, multiply by a cached decimal power, and split the result into integral and fractional pieces.
- `format_shortest_opt`:
  - Builds conservative and liberal intervals around the scaled value.
  - Emits integral digits first, then fractional digits if needed.
  - Calls `round_and_weed` once a candidate shortest representation is found; that routine walks the last digit downward if needed and rejects answers that are not uniquely safe for both `v - 1 ulp` and `v + 1 ulp`.
- `format_exact_opt`:
  - Emits digits up to buffer/limit length.
  - Stops at the point where it can decide a unique rounded representation via `possibly_round`, or returns `None` if the uncertainty interval is too wide.
  - Handles the “no room for even one digit” edge case by widening the error bound slightly and delegating to the same rounding logic.
- The non-`_opt` wrappers reuse the same buffer unsafely if the fast path returns `None`, then call Dragon fallback.

## Dependencies
- `crate::num::diy_float::Fp` for normalized 64-bit significand/exponent arithmetic.
- `crate::num::flt2dec::{round_up, Decoded, MAX_SIG_DIGITS}`.
- Dragon fallback from sibling module `strategy::dragon`.
- `MaybeUninit` for scratch digits.

## Integration Points
- Intended to be the default digit generator passed into the formatter facade in [`flt2dec/mod.rs`](../../../../../../../../../../../sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/mod.rs).
- Relies on `Decoded` invariants from `decoder.rs`, especially `mant < 1 << 61` for precision slack.
- Fallback wrappers make this module performance-critical but not solely correctness-critical; Dragon remains the completion path.

## Risks
- The correctness envelope is probabilistic only until `round_and_weed`/`possibly_round` prove uniqueness; any loosened reject condition could emit wrong digits instead of falling back.
- Cached-power table indices depend on precise exponent-range math. Off-by-one errors can invalidate normalization guarantees.
- The unsafe lifetime laundering in fallback wrappers is sound only because the buffer is reused after `None`; edits that retain aliases longer would be risky.
- Exact-mode overflow heuristics intentionally trade some false negatives for safety. Over-aggressive tightening could cause incorrect acceptance.

## Test/Build Signals
- The file is densely documented with proof sketches and is validated indirectly by float formatting roundtrip tests.
- Assertions enforce critical preconditions such as mantissa range and minimum buffer size.
- Successful builds plus passing `coretests::num::flt2dec` indicate both fast-path correctness and correct fallback boundaries.
