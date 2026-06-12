# Research: sources/linux/include/linux/toshiba.h

## Purpose
Declares the kernel helper for Toshiba laptop SMM access while including the corresponding UAPI register structure.

## Important APIs/Data Structures
The header includes `uapi/linux/toshiba.h` and declares `int tosh_smm(SMMRegisters *regs)`, which operates on SMM register state supplied by the caller.

## Control Flow
Toshiba platform drivers populate an `SMMRegisters` structure, call `tosh_smm()`, and inspect the updated registers and return code.

## Dependencies
The header depends on the UAPI definition of `SMMRegisters`.

## Integration Points
Toshiba laptop platform drivers use this low-level SMM call interface for vendor-specific hardware control.

## Risks
SMM calls are firmware-specific and can have platform side effects. Register layout is ABI-sensitive through the UAPI header.

## Test/Build Signals
Build Toshiba platform users. Hardware validation should cover supported SMM commands, error returns on unsupported systems, and register preservation expectations.
