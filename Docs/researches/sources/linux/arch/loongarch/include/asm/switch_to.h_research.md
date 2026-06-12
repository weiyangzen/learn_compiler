# Research: sources/linux/arch/loongarch/include/asm/switch_to.h

## Purpose
Defines the context-switch wrapper and low-level `resume` interface used by the scheduler to swap LoongArch task state.

## Important APIs/Data Structures
Key types: `task_struct`, `thread_info`. Notable macros/constants: `switch_to`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `asm/cpu-features.h`, `asm/fpu.h`, `asm/lbt.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
