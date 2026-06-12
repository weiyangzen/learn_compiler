# Research: sources/linux/arch/loongarch/include/asm/vdso/getrandom.h

## Purpose
Declares the LoongArch VDSO getrandom entry points and feature wiring used by the userspace-facing VDSO implementation.

## Important APIs/Data Structures
Notable macros/constants: `__ASM_VDSO_GETRANDOM_H`. Key entry points: `asm`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `asm`.

## Dependencies
Direct dependencies visible in this file include `asm/unistd.h`, `asm/vdso/vdso.h`.

## Integration Points
This file sits on the kernel/userspace boundary for the VDSO mapping and therefore must stay aligned with both kernel VDSO build code and the userspace-visible helper ABI.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
