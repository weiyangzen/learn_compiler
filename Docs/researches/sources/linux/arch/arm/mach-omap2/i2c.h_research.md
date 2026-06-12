# Research: sources/linux/arch/arm/mach-omap2/i2c.h

## Purpose
This header declares the OMAP-specific I2C reset helper used by machine and hwmod code.

## Important APIs/Data Structures
It forward-declares `struct omap_hwmod` and exports `omap_i2c_reset(struct omap_hwmod *oh)`.

## Control Flow
There is no implementation in the header.

## Dependencies
The header is intentionally light and avoids including the full hwmod definition.

## Integration Points
`common.h` includes this header so broader machine code can reference the reset helper, and `i2c.c` provides the implementation.

## Risks
The header is low-risk. The main maintenance concern is keeping the prototype aligned with the hwmod reset-callback expectations.

## Test/Build Signals
Successful compilation of `i2c.c` and any callers is the only direct signal.
