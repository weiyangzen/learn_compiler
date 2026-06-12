# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/ebb_handler.S

## Purpose
Implements the low-level EBB exception handler that saves processor state, calls the C hook, restores state, and returns with `rfebb`.

## Important APIs/Data Structures
Exports the `ebb_handler` entry used by `setup_ebb_handler()`. Defines save-area sizes for GPRs, SPRs, and VSRs plus macros to save/restore registers and emit `RFEBB`.

## Control Flow
On EBB entry, the handler builds a stack frame, saves GPR/LR/CR/CTR/XER and vector/scalar state as configured, calls into C via `ebb_hook`, restores all saved state, resets return context, and executes `rfebb` to resume interrupted code.

## Dependencies
Includes `<ppc-asm.h>` and `reg.h`. Depends on PowerPC EBB SPRs, ABI frame sizes, and optional vector state save conventions.

## Integration Points
Installed by `ebb.c` into `SPRN_EBBHR` and shared by all EBB runtime tests.

## Risks
Any missed register or ABI frame error can corrupt interrupted user code. Handler entry differs by ELF ABI, so the C setup must pass the correct address.

## Test/Build Signals
Runtime EBB tests passing without register corruption, crashes, or stuck EBB delivery validate the handler implementation.
