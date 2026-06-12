# Research: sources/linux/arch/loongarch/include/asm/dmi.h

## Purpose
Defines the LoongArch-side contract for DMI memory mapping helpers. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: dmi_early_remap, dmi_early_unmap, dmi_alloc
- functions/hooks: dmi_unmap

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as dmi_unmap. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/io.h>, <linux/memblock.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
