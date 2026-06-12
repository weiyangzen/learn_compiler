# Research: sources/gcc/libquadmath/math/acosq.c

## Purpose
Implements quad-precision arc-cosine `acosq` with several rational-approximation regions and square-root reduction near `|x| = 1`.

## Important APIs/Data Structures
- Public API: `__float128 acosq(__float128 x)`.
- Bit-level classifier: `ieee854_float128` with `words32` access.
- Large coefficient tables: `P*`, `Q*`, `rS*`, `sS*`, `pS*`, `qS*`, plus split constants for `pi/2` and anchor-point acos values.
- Math dependencies: `sqrtq`.

## Control Flow
The function first handles `|x| >= 1`, returning exact endpoint values for `±1` and NaN for out-of-domain inputs. For `|x| < 0.4375` it computes `pi/2 - asin(x)` via the shared `pS/qS` rational series; for `0.4375 <= |x| < 0.5` and `0.5 <= |x| < 0.625` it uses centered rational approximations around `0.4375` and `0.5625`; for larger magnitudes it reduces with `sqrt((1-|x|)/2)` and reconstructs either `2*asin(...)` or `pi - 2*asin(...)` depending on sign.

## Dependencies
Requires `quadmath-imp.h` for representation access and constants, and depends on `sqrtq` plus the correctness of the embedded approximation tables.

## Integration Points
`acosq` is a core real transcendental exported by `libquadmath`. Its coefficient families overlap conceptually with `asinq`, and callers depend on it for accurate behavior across the full domain without forwarding through lower-precision libc routines.

## Risks
This file is table-heavy and sensitive to coefficient corruption. Domain handling depends on exact IEEE-128 layout, and the near-1 path must balance cancellation, split-constant reconstruction, and square-root accuracy.

## Test/Build Signals
No test harness is present; quality is implied by coefficient comments and branch design. Build signals are successful compilation of the large static tables and availability of `sqrtq`; runtime domain violations intentionally manufacture NaNs.
