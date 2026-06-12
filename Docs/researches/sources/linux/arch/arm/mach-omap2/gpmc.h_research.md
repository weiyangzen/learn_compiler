# Research: sources/linux/arch/arm/mach-omap2/gpmc.h

## Purpose
This header is a thin compatibility wrapper around `<linux/omap-gpmc.h>` for legacy `mach-omap2` users.

## Important APIs/Data Structures
There are no local APIs or structs. The file simply re-exports the public OMAP GPMC header.

## Control Flow
There is no control flow.

## Dependencies
Its only dependency is `<linux/omap-gpmc.h>`.

## Integration Points
Legacy code in `mach-omap2` can include this header instead of the generic kernel header, though the comment explicitly discourages new users and notes eventual removal once OMAP3 is fully DT-only.

## Risks
The main risk is continued use of a compatibility shim slated for removal. It adds no logic of its own.

## Test/Build Signals
The only signal is successful compilation of consumers.
