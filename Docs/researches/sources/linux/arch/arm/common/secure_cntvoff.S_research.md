# Research: sources/linux/arch/arm/common/secure_cntvoff.S

## Purpose
Implements a minimal secure/monitor-mode routine to clear the ARM virtualization `CNTVOFF` register from secure state.

## Important APIs/data structures
- `ENTRY(secure_cntvoff_init)`: single exported routine.
- Uses monitor and supervisor CPU modes plus CP15 accesses to `SCR` and `CNTVOFF`.

## Control flow
The function switches to monitor mode, reads the secure configuration register, temporarily sets the non-secure bit, writes zero to `CNTVOFF` via `mcrr p15, 4, ..., c14`, restores the original secure configuration, switches back to SVC mode, and returns.

## Dependencies
Depends on ARMv7-A assembly support and the virtualization extensions being implemented. It uses only `linux/linkage.h` and `asm/assembler.h` macros for symbol/return syntax.

## Integration points
This is an architecture helper likely invoked by platform bring-up code that needs a known virtual counter offset before normal timer use. It complements the arch timer register helpers in `arch_timer.h`.

## Risks
It assumes secure monitor access is available and that Linux or firmware may legally toggle `SCR.NS`. On systems where secure firmware owns this state, calling it from the wrong context would be invalid. There is no runtime checking beyond the comment contract.

## Test/build signals
Build signal is just successful assembly of the standalone symbol. Runtime success is implicit: later timer users observe a zeroed virtual counter offset.
