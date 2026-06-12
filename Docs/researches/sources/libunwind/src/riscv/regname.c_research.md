# Research: sources/libunwind/src/riscv/regname.c

## Purpose
Maps RISC-V register numbers to readable ABI names such as `ra`, `sp`, and `f10`. It improves diagnostics rather than unwind behavior directly.

## Important APIs/Data Structures
Main data structure is static `regname[]` covering integer regs, FP regs, and `pc`. Exported API is `unw_regname(unw_regnum_t reg)`.

## Control Flow
Simple bounds check then table lookup or `"???"` fallback.

## Dependencies
Depends on `unwind_i.h` and register constants.

## Integration Points
Used by debug logging in register access, stepping, and resume paths and by any caller that stringifies RISC-V register numbers.

## Risks
Main risk is stale coverage if the backend grows more architectural registers.

## Test/Build Signals
Best signal is accurate register names in RISC-V debug output.
