# Research: sources/linux/arch/m68k/fpsp040/decbin.S

## Purpose
This routine converts a normalized packed BCD value from the FPSP frame into an extended-precision binary value in `fp0`. It is the inverse of the decimal formatting path and part of the 68040 FPSP decimal-conversion support.

## Important APIs/Data Structures
- `decbin`: main entry point.
- Helper labels exported as separate symbols: `calc_e`, `calc_m`, `pwrten`, `norm`, `ap_st_z`, and `ap_st_n`.
- Scratch fields `FP_SCR1`, `L_SCR1`, and input field `ETEMP`: working storage in the FPSP frame.
- External references `PTENRN`, `PTENRM`, and `PTENRP`: power-of-ten tables with different rounding directions.
- Constants `FZERO`, `FONE`, `FTEN`, and `RTABLE`: used during mantissa/exponent construction and rounding-mode selection.

## Control Flow
The routine starts by converting the decimal exponent digits into a signed binary exponent (`calc_e`), subtracting 16 to account for mantissa interpretation. It then converts the packed mantissa digits into a floating-point accumulator in `fp0` (`calc_m`). Next it counts leading or trailing zeros and adjusts mantissa/exponent normalization through `ap_st_z` or `ap_st_n`, computes a power-of-ten factor in `fp1` with directed rounding via `pwrten`, and finally multiplies or divides the mantissa by that factor depending on exponent sign. Before returning it checks for inexact conditions and may signal that unimplemented-stack fixup is needed.

## Dependencies
The file depends on the FPSP frame layout in `fpsp.h`, the shared power-of-ten tables elsewhere in the directory, and 68040 FPU instructions. It assumes non-exceptional decimal inputs have already been separated from NaN/Inf/zero cases by outer FPSP code.

## Integration Points
`decbin` is a core helper in the FPSP decimal input path. Other FPSP code can also call exported helper labels such as `pwrten` or `norm` as internal subroutines.

## Risks
The routine carefully manages normalization, decimal representation variants, directed rounding, and inexact exception propagation. Numeric bugs here would produce subtly wrong binary values even when parsing apparently simple decimal inputs.

## Test/Build Signals
- Built as part of the FPSP assembly set.
- There are no direct tests; validation is correct 68040 decimal-to-binary conversion across large exponents, trailing-zero variants, and inexact cases.
- Build success depends on assembler compatibility with FPSP macros and FPU syntax.
