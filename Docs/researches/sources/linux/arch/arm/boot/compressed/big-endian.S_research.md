# Research: sources/linux/arch/arm/boot/compressed/big-endian.S

## Purpose
This tiny startup fragment switches the ARM CPU into big-endian mode for decompressor execution on configurations that require BE32 and have CP15 available.

## Important APIs/data structures
- It reads and writes CP15 control register `c1` and sets bit 7 to enable big-endian mode.

## Control flow
- The code runs from the `.start` section, reads the control register, sets the endian bit, and writes it back.

## Dependencies
- Only built under the config conditions imposed by `arch/arm/boot/compressed/Makefile`.
- Requires a CP15-capable CPU.

## Integration points
- Linked into the decompressor startup sequence before normal C code runs.

## Risks
- Endianness changes this early are inherently sensitive; executing it on unsupported hardware or in the wrong configuration would be catastrophic.

## Test/build signals
- Build-time inclusion is the primary signal. Runtime validation is indirect through successful big-endian decompressor execution.
