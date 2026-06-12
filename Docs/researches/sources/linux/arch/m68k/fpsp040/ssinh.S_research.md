# Research: sources/linux/arch/m68k/fpsp040/ssinh.S

## Purpose
Implements hyperbolic sine for the 68040 FPSP, with a normal path using `expm1`, a large-argument scaled exponential path, and a denormal entry that delegates to generic denormal handling.

## Important APIs/Data Structures
- Exported entry points: `ssinh`, `ssinhd`.
- Constants `T1` and `T2`, the leading/trailing parts of `16381*log(2)` used to avoid premature overflow.
- External helpers: `setox`, `setoxm1`, `t_frcinx`, `t_ovfl`, `t_extdnrm`.

## Control Flow
- `ssinhd` immediately branches to `t_extdnrm` for denormalized inputs.
- `ssinh` loads the argument, strips the sign for magnitude checks, and compares against the `16380*log2` threshold.
- The common case computes `z = expm1(|x|)` via `setoxm1`, then evaluates `sign(x) * 0.5 * (z + z/(1+z))`.
- `SINHBIG` handles large but not yet overflowing inputs by subtracting `16381*log2` in two pieces, calling `setox`, and multiplying by a prebuilt sign/exponent scaling factor.
- Inputs above the final bound branch to `t_ovfl`.

## Dependencies
- Uses FPSP calling conventions but notably does not include `fpsp.h`; it relies on fixed register and stack usage plus external helper contracts.
- Needs `setoxm1` and `setox` to provide exponential kernels with the expected `%fp0`/FPCR behavior.
- Depends on shared exception-tail code `t_frcinx` and overflow path `t_ovfl`.

## Integration Points
- Dispatched from `tbldo.S` for `fsinh` normal and denormal cases.
- Returns its result in `%fp0` and hands off final exception normalization to `t_frcinx`.
- Large-value handling is coordinated with the common overflow machinery rather than implemented locally.

## Risks
- The routine temporarily saves and restores FPCR state around helper calls; incorrect restoration would leak exception mode changes.
- The scaled-large-argument path depends on exact split constants `T1`/`T2`; drift there would reduce overflow margin or accuracy.
- Denormal behavior is wholly externalized, so dispatcher mistakes would bypass the intended path.

## Test/Build Signals
- No explicit tests in the file.
- Header comments specify accuracy and performance targets.
- Build-time coupling is small but strict: unresolved `setox`, `setoxm1`, `t_frcinx`, `t_ovfl`, or `t_extdnrm` would break linkage.
