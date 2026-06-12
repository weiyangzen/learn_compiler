# Research: sources/linux/arch/m68k/fpsp040/stwotox.S

## Purpose
Implements `2**x` and `10**x` for the 68040 FPSP, including denormal entry points, overflow/underflow signaling, table-assisted exponent decomposition, and a shared polynomial `exp(r)` core.

## Important APIs/Data Structures
- Exported entry points: `stwotox`, `stwotoxd`, `stentox`, `stentoxd`.
- Bound tables `BOUNDS1` and `BOUNDS2`.
- Conversion constants `L2TEN64`, `L10TWO1`, `L10TWO2`, `LOG10`, `LOG2`.
- Polynomial coefficients `EXPA1`..`EXPA5`.
- Lookup table `EXPTBL` for `2**(j/64)`.
- External tails `t_ovfl` and `t_frcinx`.

## Control Flow
- Denormal entry points return `1 + x` directly for tiny denormal inputs.
- `stwotox` checks magnitude against `2^-70` and the overflow threshold, decomposes `x = N/64 + r`, scales `r` by `log(2)`, and enters `expr`.
- `stentox` first rescales through `log2(10)` so the same `expr` engine can be reused.
- `expr` fetches `2**(j/64)` from `EXPTBL`, adjusts exponents for `M` and `M'`, evaluates the small polynomial approximation to `exp(r)`, and combines the pieces.
- `EXPSM`, `EXPBIG`, and `EXPNEG` cover tiny, overflow, and underflow-triggering outcomes.

## Dependencies
- Includes `fpsp.h`.
- Uses shared FPSP argument/result conventions and common overflow/inexact tails.
- Numerically depends on the internal consistency of the constant tables and exponent-splitting logic.

## Integration Points
- Registered in `tbldo.S` for `ftwotox` and `ftentox` dispatch.
- Returns through `t_frcinx` so common exception bookkeeping can run.
- Reuses the same FPSP frame and helper conventions as the other transcendental routines.

## Risks
- The table-driven split between `M`, `M'`, and `j` is compact but fragile; an indexing mistake changes both magnitude and mantissa.
- `10**x` depends on several split constants to avoid cancellation; altering them without recomputing the whole scheme would break accuracy.
- Overflow and underflow paths intentionally manufacture exceptions, so wrong bounds would affect visible exception semantics.

## Test/Build Signals
- No self-tests appear in the source.
- The header comments define the intended algorithm and accuracy expectations.
- Build-time validation is mainly linkage with the common FPSP support code; runtime validation should include tiny inputs, threshold values, and positive/negative overflow edges for both bases.
