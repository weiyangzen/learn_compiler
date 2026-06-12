# Research: sources/linux/arch/loongarch/include/asm/sigframe.h

## Purpose
Defines the LoongArch signal frame container used when user-mode signal trampolines are built on the user stack.

## Important APIs/Data Structures
Key types: `rt_sigframe`, `siginfo`, `ucontext`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `asm/siginfo.h`, `asm/ucontext.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
