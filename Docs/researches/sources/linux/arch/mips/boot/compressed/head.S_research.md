# Research: sources/linux/arch/mips/boot/compressed/head.S

## Purpose
Assembly entrypoint for the compressed MIPS kernel image that establishes early machine state and transfers control into the C decompressor.

## Important APIs/Data Structures
- This file exposes most of its value through its presence in the build or through tiny shim logic rather than a wide local API surface.

## Control Flow
The code performs the earliest register, stack, and BSS setup, then calls into `decompress_kernel()` and finally jumps to the decompressed kernel entry.

## Dependencies
- Headers: `<asm/asm.h>`, `<asm/regdef.h>`

## Integration Points
It is the direct bridge from firmware/bootloader entry into the compressed-kernel runtime.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
