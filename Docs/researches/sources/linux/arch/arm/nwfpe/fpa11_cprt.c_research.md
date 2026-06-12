# Research: sources/linux/arch/arm/nwfpe/fpa11_cprt.c

## Purpose
This file emulates CPRT-class FPA11 instructions: integer/FP conversions, status-register transfers, and floating-point comparisons.

## Important APIs/Data Structures
- Exported entry points are `EmulateCPRT`, `PerformFLT`, and `PerformFIX`; `PerformComparison` is the main internal comparison helper.
- Uses `struct roundingData`, `FPA11` register-type/state arrays, and register/CPSR helpers from `fpa11.inl` and `fpmodule.inl`.
- Comparison logic relies on `FPSR` condition-code bits and SoftFloat comparison helpers across single, double, and optional extended types.

## Control Flow
- `EmulateCPRT` fast-paths comparison instructions by checking bit `0x800000`; otherwise it switches on the opcode subfield to handle `FLT`, `FIX`, `WFS`, or `RFS`.
- `PerformFLT` converts an integer GPR value into the requested FP precision and updates the destination FP register/type.
- `PerformFIX` converts an FP register into a 32-bit integer GPR according to the source type.
- `PerformComparison` promotes operands as needed, handles constants and NaN/unordered cases, computes N/Z/C/V-style flag bits, and updates condition codes/FPSR semantics.

## Dependencies
- Depends on `fpa11.h`, `fpopcode.h`, `fpa11.inl`, `fpmodule.h`, `fpmodule.inl`, and `softfloat.h`.
- Extended comparison logic is gated by `CONFIG_FPE_NWFPE_XP`.

## Integration Points
- Called from the top-level dispatcher in [`sources/linux/arch/arm/nwfpe/fpa11.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11.c).
- Reads and writes trapped integer registers and status state through the inline register-access layer.

## Risks
- Comparison semantics are tricky because NaN handling, negated comparisons, and alternate carry-flag behavior all matter for ABI compatibility.
- Integer conversion corner cases depend on SoftFloat and rounding-mode selection.
- Because the file mixes status-register operations with arithmetic conversions, bugs can present as either wrong numbers or wrong condition codes.

## Test/Build Signals
- Build signal is clean compilation with all inline helpers and SoftFloat symbols resolved.
- Runtime validation is correct FLT/FIX behavior and correct condition-code updates after CMF/CNF/CMFE/CNFE-style operations.
- No dedicated tests are embedded here.

