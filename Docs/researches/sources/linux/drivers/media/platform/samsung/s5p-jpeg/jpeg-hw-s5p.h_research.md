# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.h

## Purpose
This header declares the original S5P JPEG hardware helper API and hardware limits.

## Important APIs/Data Structures
It defines minimum and maximum JPEG dimensions, raw input/output mode constants, and prototypes for reset, power, mode, subsampling, DRI, table selection, dimensions, interrupt enables/status clears, stream bound, raw output format, DMA addresses, coefficients, start, status checks, interrupt clear, and compressed-size readback.

## Control Flow
The header has no runtime flow. It defines the function boundary between common JPEG core logic and S5P-specific register programming.

## Dependencies
It includes Linux I/O, V4L2 definitions, and `jpeg-regs.h`. Its constants are used by common format negotiation in `jpeg-core.c`, not only by the S5P hardware file.

## Integration Points
Implemented by `jpeg-hw-s5p.c` and included by `jpeg-core.c`. The core also uses width/height bounds from this header for all JPEG variants.

## Risks
The min/max dimension constants are shared across variants, so variant-specific limits cannot be expressed through this header alone. The S5P helper set supports fewer formats than newer hardware families.

## Test/Build Signals
Compilation of the JPEG driver validates prototypes and constants. Runtime validation is through S5P encode/decode setup and IRQ completion.
