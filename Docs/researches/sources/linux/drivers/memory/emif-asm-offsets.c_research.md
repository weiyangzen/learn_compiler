# Research: sources/linux/drivers/memory/emif-asm-offsets.c

## Purpose
This helper source exists to emit TI EMIF SRAM assembly offsets for low-level power-management code. It is a tiny build-time program rather than a runtime driver.

## Important APIs/Data Structures
The only external API used is `ti_emif_asm_offsets()` from `<linux/ti-emif-sram.h>`. There are no local data structures, no MMIO definitions, and no device model integration in this file.

## Control Flow
`main()` calls `ti_emif_asm_offsets()` and returns zero. The function invoked from the included header is expected to produce assembler-visible offset definitions during the kernel build's offset-generation phase.

## Dependencies
The file depends entirely on `linux/ti-emif-sram.h` for the offset-emission routine and the structures whose offsets must match assembly code. It does not include `emif.h` directly in this file.

## Integration Points
Its output is consumed by TI EMIF SRAM/assembly PM paths that need C structure offsets without duplicating layout constants manually. The source is part of the build plumbing around EMIF suspend/self-refresh support.

## Risks
The main risk is drift between C structures and assembly if this generator is not built or consumed correctly. Since the source has no conditional logic, failures are likely build/link integration problems rather than runtime defects.

## Test/Build Signals
The primary signal is successful compilation and execution in the build stage that generates asm offsets. Any missing `ti_emif_asm_offsets()` declaration or incompatible host build setup should fail early.
