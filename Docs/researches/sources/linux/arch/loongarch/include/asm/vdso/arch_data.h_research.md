# Research: sources/linux/arch/loongarch/include/asm/vdso/arch_data.h

## Purpose
Defines per-architecture data carried in the LoongArch VDSO data page.

## Important APIs/Data Structures
Key types: `vdso_pcpu_data`, `vdso_arch_data`. Notable macros/constants: `_VDSO_ARCH_DATA_H`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `asm/asm.h`, `asm/vdso.h`.

## Integration Points
This file sits on the kernel/userspace boundary for the VDSO mapping and therefore must stay aligned with both kernel VDSO build code and the userspace-visible helper ABI.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
