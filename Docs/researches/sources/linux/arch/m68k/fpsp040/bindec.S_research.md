# Research: sources/linux/arch/m68k/fpsp040/bindec.S

## Purpose
This assembly routine converts an extended-precision floating-point value into packed BCD form as part of the 68040 FPSP. It handles normalized, unnormalized, and denormalized inputs and applies the k-factor formatting rules from the 68882 model.

## Important APIs/Data Structures
- `bindec`: main entry point that takes the operand at `a0` and k-factor in `d0`.
- `BINDEC_FLG`, `FP_SCR1`, `FP_SCR2`, `L_SCR1`, `L_SCR2`: scratch fields in the FPSP frame used throughout the conversion.
- External references `binstr`, `sintdo`, `ptenrn`, `ptenrm`, `ptenrp`: helper routine and power-of-ten tables.
- Internal stages `un_de_norm`, `A2_str`, `A3_cont`, `A9_loop`, `A14_st`, `A15_st`, `A16_st`: labels mirroring the documented algorithm.

## Control Flow
The routine follows the algorithm documented in its comments: it normalizes denormal inputs, forms `abs(X)`, approximates `ILOG`, computes output length and scaling, forces round-to-zero for the scaling step, converts the scaled mantissa to an integer using `sintdo`, may loop once more if the result has the wrong digit count, then converts mantissa and exponent separately to BCD using `binstr` before writing sign bits into the final string. It also uses directed rounding tables when building powers of ten and handles denormal/zero edge cases specially.

## Dependencies
The routine depends heavily on the FPSP frame layout from `fpsp.h`, helper routines elsewhere in the FPSP directory, and the Motorola FPU instruction set. It expects the surrounding FPSP environment to preserve frame semantics and interpret flags like `BINDEC_FLG`.

## Integration Points
`bindec` is one stage in the full FPSP conversion/emulation pipeline. It calls `binstr` from the same directory and `sintdo` from the FPSP integer-conversion path, and it consumes the shared power-of-ten tables used across decimal conversion helpers.

## Risks
This is numerically delicate code: it explicitly manages rounding mode, inexact flags, denorm handling, and digit-count correction loops. Errors here would yield wrong decimal representations even if the binary FPU state were otherwise correct.

## Test/Build Signals
- Built unconditionally as part of the FPSP Makefile.
- There are no local tests; validation depends on correct 68040 decimal conversion behavior for normal, denormal, and edge-case inputs.
- Build success mainly indicates assembler compatibility with the FPSP macros and instruction syntax.
