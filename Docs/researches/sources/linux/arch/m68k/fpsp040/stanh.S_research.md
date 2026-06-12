# Research: sources/linux/arch/m68k/fpsp040/stanh.S

## Purpose
Implements hyperbolic tangent for the 68040 FPSP, splitting work among a small-input identity path, an `expm1`-based core path, a large-input `exp`-based correction path, and a saturating near-`±1` path.

## Important APIs/Data Structures
- Exported entry points: `stanh`, `stanhd`.
- Scratch aliases over `fpsp.h` frame storage: `X`, `SGN`, and `V`.
- Bound table `BOUNDS1` holding the `2^-40` and `(5/2)log2` thresholds.
- External helpers `setox`, `setoxm1`, `t_frcinx`, and `t_extdnrm`.

## Control Flow
- `stanhd` delegates denormal inputs to `t_extdnrm`.
- `stanh` copies the operand into scratch storage, checks whether the magnitude lies in the fast middle interval, and preserves the sign separately.
- The common path doubles `|x|`, calls `setoxm1`, and computes `sign * z/(z+2)`.
- `TANHBORS` handles out-of-band values: small magnitudes return the input, medium-large magnitudes call `setox` and evaluate `sign - sign*2/(1+z)`, and `TANHHUGE` synthesizes a rounded `±1` using a tiny correction term.
- All successful paths tail into `t_frcinx`.

## Dependencies
- Includes `fpsp.h` and uses its per-frame scratch offsets directly.
- Relies on the package exponential kernels and shared denormal/inexact-tail helpers.

## Integration Points
- Registered in `tbldo.S` for `ftanh`.
- Shares exception completion behavior with other transcendental kernels through `t_frcinx`.
- The routine’s scratch layout assumes the standard FPSP frame at `%a6`.

## Risks
- The piecewise thresholds are close to overflow/rounding boundaries; any constant drift would change both accuracy and saturation behavior.
- The code repacks sign and exponent bits manually in scratch memory, which is brittle against frame layout changes.
- Because the large-argument path synthesizes `1 - tiny`, testing must verify rounding-mode expectations.

## Test/Build Signals
- No embedded tests.
- The header documents accuracy and performance targets.
- Build-time correctness mainly depends on `fpsp.h` layout and linkage to `setox`, `setoxm1`, `t_frcinx`, and `t_extdnrm`.
