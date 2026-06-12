# Research: sources/linux/arch/mips/boot/compressed/dbg.c

## Purpose
Implements decompressor-side character, string, and hexadecimal debug output for the compressed MIPS kernel.

## Important APIs/Data Structures
- Key functions: `putc()`, `puts()`, `puthex()`

## Control Flow
`putc()` is the primitive backend entrypoint and `puts()` / `puthex()` build on it to print status lines during decompression.

## Dependencies
- Headers: `<linux/compiler.h>`, `<linux/types.h>`, `"decompress.h"`
- Representative call dependencies: `puts()` -> `putc()`; `puthex()` -> `puts()`

## Integration Points
Used by `decompress.c` and backed by one of the compressed-boot UART or PROM output implementations.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
