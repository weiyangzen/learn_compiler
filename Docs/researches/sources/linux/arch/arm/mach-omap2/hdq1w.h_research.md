# Research: sources/linux/arch/arm/mach-omap2/hdq1w.h

## Purpose
This header shares the minimal HDQ1W register definitions and reset prototype needed by the OMAP machine layer and the HDQ reset implementation.

## Important APIs/Data Structures
Important items are `HDQ_CTRL_STATUS_OFFSET`, `HDQ_CTRL_STATUS_CLOCKENABLE_SHIFT`, and the prototype `omap_hdq1w_reset(struct omap_hwmod *oh)`.

## Control Flow
There is no implementation here. The header just publishes the constants used by the reset sequence.

## Dependencies
It includes `omap_hwmod.h` for the reset callback signature.

## Integration Points
`hdq1w.c` uses the constants directly, and the hwmod layer can include the header to reference the custom reset prototype.

## Risks
The comment notes that drivers should eventually consume these shared macros directly, so the file currently sits in a partial-integration state. Otherwise the risk is limited to incorrect register constants.

## Test/Build Signals
Build success of `hdq1w.c` and any callers is the only direct signal.
