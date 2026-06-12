# Research: sources/libunwind/src/riscv/getcontext.S

## Purpose
Saves the current RISC-V execution context into the backend’s expected `ucontext` layout. It is the low-level primitive behind local context capture on RISC-V.

## Important APIs/Data Structures
Main symbol is `_Uriscv_getcontext`. Important layout assumptions come from `offsets.h` and `asm.h`, especially `UC_MCONTEXT_REGS_OFF`, `SZREG`, and `SZFREG`.

## Control Flow
Linear assembly path: save `ra` into both the stored PC slot and saved `ra` slot, save `sp`, preserved integer registers, argument registers, and selected callee-saved FP registers plus `FCSR`, then return `0` in `a0`.

## Dependencies
Depends on `offsets.h` and `asm.h`, plus agreement with the C-side interpretation of saved context layout.

## Integration Points
Used by local init/resume machinery that expects the saved context layout to match what the C backend and `setcontext.S` consume.

## Risks
Main risk is layout mismatch between assembly and C-side context interpretation.

## Test/Build Signals
Build signal is successful assembly under the active ABI macros. Runtime signal is correct round-trip capture and later restoration of saved context state.
