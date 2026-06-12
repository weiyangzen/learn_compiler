# Research: sources/linux/arch/arm/mach-omap1/flash.h

## Purpose
Tiny header that exposes the OMAP1 flash VPP helper to board files.

## Important APIs/Data Structures
- Forward declaration of `struct platform_device`.
- Prototype for `omap1_set_vpp()`.

## Control Flow
- No executable logic; it is an interface declaration.

## Dependencies
- Includes `<linux/mtd/map.h>` because the common flash platform-data structures use it.
- Used by board files that create `physmap-flash` devices.

## Integration Points
- Lets board MTD descriptions point at the shared VPP helper without duplicating declarations.

## Risks
- Minimal; the main risk is declaration drift if the implementation signature changes.

## Test/Build Signals
- Build signal is successful compilation of board files referencing `omap1_set_vpp`.
- Runtime validation is indirect through correct flash VPP control.
