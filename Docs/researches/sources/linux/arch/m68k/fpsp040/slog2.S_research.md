# Research: sources/linux/arch/m68k/fpsp040/slog2.S
## Purpose
`slog2.S` layers base-10 and base-2 logarithm entry points on top of the natural-log kernel in `slogn.S`. It also special-cases exact powers of two for `log2`.

## Important APIs/Data Structures
The exported entry points are `slog10d`, `slog10`, `slog2d`, and `slog2`. The file defines reciprocal constants `INV_L10` and `INV_L2` used to scale natural-log results. It imports `t_frcinx`, `t_operr`, `slogn`, and `slognd`.

## Control Flow
Each denormal entry first rejects negative inputs by branching to `invalid`, otherwise saves `d1`, clears FPCR state, calls `slognd`, restores the user FPCR, multiplies by the relevant reciprocal constant, and finishes via `t_frcinx`. The normalized `slog10` path is analogous but calls `slogn`. The normalized `slog2` path first checks whether the operand is exactly `2^k` by testing low mantissa words; if so it extracts the unbiased exponent directly, restores the user FPCR, and returns that exact integer as `fp0`. Non-power-of-two inputs fall back to `slogn` followed by multiplication by `INV_L2`.

## Dependencies
The file depends on `slogn.S` for all natural-log work and on `kernel_ex.S` for final inexact or invalid-operation handling. It does not include `fpsp.h` directly.

## Integration Points
`do_func.S` dispatches `flog10` and `flog2` here after any operand normalization/prechecks. The power-of-two shortcut avoids unnecessary work but still integrates with the shared `t_frcinx` completion path.

## Risks
The exact-power-of-two optimization assumes the extended-format mantissa layout precisely, so format misunderstandings would return wrong exact results. Negative-input rejection is delegated uniformly to `t_operr`, which is correct only if upstream never routes NaNs or other excluded classes here without prior screening.

## Test/Build Signals
The file’s introductory comment documents the step-by-step algorithm for each public entry point, including the exact-power-of-two shortcut for `slog2`. The imported symbols and reciprocal constants make cross-file dependencies explicit. No standalone tests are included.
