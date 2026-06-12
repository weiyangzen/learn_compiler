# Research: sources/linux/arch/riscv/include/asm/dmi.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `__ASM_DMI_H`, `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `__ASM_DMI_H`, `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`, `dmi_unmap`, `dmi_alloc`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASM_DMI_H.

## Dependencies
- Direct includes: `linux/io.h`, `linux/slab.h`.

## Integration Points
Integration happens through neighbor headers such as `linux/io.h`, `linux/slab.h`; macro-based inclusion sites using `__ASM_DMI_H`, `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`, `dmi_unmap`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
