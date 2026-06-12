# Research: sources/linux/arch/arc/kernel/fpu.c

## Purpose
Implements ARC floating-point save/restore and initial task FPU state setup.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
ARCompact uses exchange-style instructions to save outgoing and load incoming DPFP register pairs efficiently during context switch. ARCv2 saves and restores control/status AUX registers and initializes default state for new threads.

## Dependencies
- Includes: <linux/sched.h>, <asm/fpu.h>

## Integration Points
Invoked from the `switch_to()` macro and `start_thread()`, and gated by the ARC FPU Kconfig options.

## Risks
FPU context bugs are data-corruption bugs. The ARCompact exchange trick is especially opaque and depends on exact register semantics.

## Test/Build Signals
Exercised by context switches on FPU-enabled kernels and by exec/fork paths that initialize user register state.
