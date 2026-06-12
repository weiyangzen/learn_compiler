# Research: sources/libunwind/src/riscv/Gregs.c

## Purpose
Implements RISC-V cursor register access over stored DWARF locations. It handles special rules for `x0`, `PC`, and `SP`, plus ordinary floating-point register access.

## Important APIs/Data Structures
Important APIs are `tdep_access_reg()` and `tdep_access_fpreg()`. Key state is `c->dwarf.loc[]`, `c->dwarf.ip`, and `c->dwarf.cfa`.

## Control Flow
The scalar accessor rejects FPR numbers, special-cases `x0` as read-only zero, treats `UNW_TDEP_IP` as the cached PC using location slot 0, treats `UNW_TDEP_SP` as read-only CFA, and uses DWARF get/put helpers for everything else. The FP accessor validates the FPR range and uses `dwarf_getfp()`/`dwarf_putfp()`.

## Dependencies
Depends on `unwind_i.h` and the common DWARF helper layer.

## Integration Points
Used by save-location queries, resume state staging, stepping, and external register inspection on RISC-V cursors.

## Risks
Main risk is the intentional aliasing of PC onto slot 0, which means all related code must preserve the same convention.

## Test/Build Signals
Runtime signal is correct handling of `x0`, `PC`, `SP`, and FPR accesses on live cursors.
