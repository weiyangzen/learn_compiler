# Research: sources/llvm-project/flang/include/flang/Runtime/magic-numbers.h

## Purpose
Defines numeric constants shared between C/C++ runtime code and generated/predefined Fortran modules, including default unit numbers, IOSTAT/STAT values, and IEEE module encodings.

## Important APIs/Data Structures
- Default unit constants: `FORTRAN_DEFAULT_OUTPUT_UNIT`, `FORTRAN_DEFAULT_INPUT_UNIT`, and `FORTRAN_ERROR_UNIT`.
- IOSTAT values: EOF, EOR, flush, and inquire-internal-unit.
- STAT values for coarray/image/lock states, command/environment conditions, `MOVE_ALLOC`, bad pointer deallocation, and missing CWD.
- IEEE class, flag, rounding, and storage extent constants.

## Control Flow
No runtime control flow. This header is preprocessor-only and explicitly designed for inclusion from both Fortran-related generation and C/C++ code.

## Dependencies
No external includes are required.

## Integration Points
Used by `iostat-consts.h`, I/O runtime, command/environment runtime, coarray status handling, and predefined intrinsic modules such as ISO_FORTRAN_ENV and IEEE modules.

## Risks
The constants are ABI and language-visible. Numeric changes can break compiled code, module files, or standard-mandated status behavior. Comments note that `CFI_ERROR_xxx` values are small positives, so STAT values start at 100 to avoid conflicts.

## Test/Build Signals
Tests should compare predefined module named constants to these values, check status signs and exact values for standard-mandated cases, and validate IEEE flag/class/rounding encodings used by intrinsic module procedures.
