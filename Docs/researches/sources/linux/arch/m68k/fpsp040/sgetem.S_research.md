# Research: sources/linux/arch/m68k/fpsp040/sgetem.S
## Purpose
`sgetem.S` implements the `fgetexp` and `fgetman` style helpers for the FPSP package. It extracts either the unbiased exponent or the normalized mantissa from an extended-format operand, with separate denormal-aware entry points.

## Important APIs/Data Structures
The exported symbols are `sgetexp`, `sgetexpd`, `sgetman`, and `sgetmand`. A local helper `shft` shifts a denormal mantissa until the hidden bit position is restored. The code reads and writes `LOCAL_EX`, `LOCAL_HI`, `LOCAL_LO`, `USER_FPCR`, and `LOCAL_SGN` through the `a0` operand pointer and `fpsp.h` field definitions.

## Control Flow
`sgetexp` strips the sign bit from the exponent, subtracts the extended-format bias `0x3fff`, and converts the result to `fp0`. `sgetexpd` first normalizes a denormal operand via `nrm_set`, then returns the adjusted exponent the same way. `sgetman` clears precision/mode bits from the saved user FPCR before loading the mantissa, rewrites the exponent field to signed `+/-0x3fff`, and returns the resulting normalized significand in `fp0`. `sgetmand` first shifts the mantissa into normalized position with `shft`, writes it back, and then falls into `sgetman`.

## Dependencies
The file imports `nrm_set` and includes `fpsp.h`. It depends on the dispatcher supplying `a0` pointing at the correct operand slot in FPSP memory.

## Integration Points
`do_func.S` or its jump tables dispatch `fgetexp`/`fgetman` here after operand preprocessing. The normalization helper shared with `round.S` ensures denormal inputs are handled consistently with the rest of the FPSP library.

## Risks
`sgetman` rewrites the operand image in place before loading it into `fp0`, so callers must treat the operand slot as scratchable. The denormal path’s `shft` helper is hand-written bit manipulation across two mantissa words; off-by-one errors there would silently alter returned significands. The code also assumes the saved user FPCR can be sanitized by masking off low bits without affecting caller expectations.

## Test/Build Signals
The file has strong explanatory comments for each public entry point and for the `shft` helper. The small exported API surface and limited dependencies make it easy to link-review. No standalone tests are present.
