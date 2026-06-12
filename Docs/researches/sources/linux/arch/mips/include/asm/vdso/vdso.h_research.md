# Research: sources/linux/arch/mips/include/asm/vdso/vdso.h

## Purpose
Defines the kernel-side MIPS VDSO image description and its special mapping interface. It links generic VDSO data-page concepts to the arch-specific image objects installed into user mappings.

## Important APIs/Data Structures
Key structs: `struct vdso_time_data`. Prominent macros/constants: `__VDSO_PAGES`.

## Control Flow
Declarative in the header; runtime flow lives in VDSO mapping/setup code that uses the `mips_vdso_image` description and special mapping hooks.

## Dependencies
Direct dependencies: `asm/sgidefs.h`, `vdso/page.h`, `asm/asm.h`, `asm/vdso.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by MIPS VDSO installation code, time data mapping, and the per-ABI VDSO image definitions.

## Risks
VDSO mapping bugs break userspace time/syscall fast paths and are ABI visible immediately.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_MIPSR6`, `CONFIG_CLKSRC_MIPS_GIC`. The file is mostly declarative and is centered on exported types rather than callable code paths.
