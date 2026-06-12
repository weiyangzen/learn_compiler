# Research: sources/linux/arch/loongarch/include/asm/vdso.h

## Purpose
Publishes LoongArch VDSO image metadata and install hooks used when the kernel maps the arch-specific VDSO into user processes.

## Important APIs/Data Structures
Key types: `loongarch_vdso_info`, `vm_special_mapping`. Notable macros/constants: `__ASM_VDSO_H`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `linux/mm.h`, `linux/mm_types.h`, `vdso/datapage.h`, `asm/barrier.h`.

## Integration Points
This file sits on the kernel/userspace boundary for the VDSO mapping and therefore must stay aligned with both kernel VDSO build code and the userspace-visible helper ABI.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
