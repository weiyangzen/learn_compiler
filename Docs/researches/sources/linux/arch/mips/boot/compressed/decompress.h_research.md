# Research: sources/linux/arch/mips/boot/compressed/decompress.h

## Purpose
Defines the shared interface for the compressed-kernel runtime, including helper prototypes, boot addresses, decompressor globals, and backend hooks.

## Important APIs/Data Structures
- Notable macros/constants: `_DECOMPRESSOR_H`, `putc`, `puts`, `puthex`

## Control Flow
Header-only contract; it shapes the interaction between the boot assembly, decompressor core, and UART/debug helpers rather than executing logic itself.

## Dependencies
- Dependencies are mostly implicit through build inclusion and standard architecture headers.

## Integration Points
Imported by the compressed boot C and assembly sources.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
