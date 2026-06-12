# Research: sources/linux/arch/powerpc/platforms/pasemi/powersave.S

## Purpose
Provides the assembly entry points for PA Semi CPU idle and low-power state transitions. It encapsulates the processor instruction sequences needed for spin, doze, nap, sleep, or related power-save modes.

## Important APIs/Data Structures
The notable exported concepts are the encoded power instructions `DOZE`, `NAP`, `SLEEP`, and `RVW`, along with the assembly routines referenced by `idle.c` such as `idle_spin` and `idle_doze`. The `PRE_SLEEP_SEQUENCE` macro captures repeated low-level setup work performed before entering a sleep state.

## Control Flow
The assembly paths save required state, execute the appropriate power-management instruction, and return through the architecture wakeup path expected by the exception handler in `idle.c`. This file does not make policy decisions; it supplies the exact instruction-level transitions chosen elsewhere.

## Dependencies
Depends on processor, page, thread, cache, and offset macros from PowerPC assembly headers. Its correctness also depends on the wake-recovery logic implemented in `idle.c`.

## Integration Points
Consumed through declarations in `pasemi.h` and selected by the PA Semi idle-mode policy. It is the low-level implementation backing the machine descriptor’s `power_save` hook.

## Risks
Assembly power-save paths are highly sensitive to register preservation, wake semantics, and CPU errata. Any mismatch with the exception-recovery path can leave the CPU returning to the wrong address or with partially restored state.

## Test/Build Signals
Build signal is successful assembly and linkage into `powersave.o`. Runtime signal is the ability to enter and exit the chosen idle mode without losing execution state or hanging during wakeup.
