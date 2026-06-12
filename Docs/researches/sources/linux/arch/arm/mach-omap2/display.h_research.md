# Research: sources/linux/arch/arm/mach-omap2/display.h

## Purpose
This header defines the small OMAP2+ display integration interface shared by the machine layer.

## Important APIs/Data Structures
Its main data structure is `struct omap_dss_dispc_dev_attr`, which currently exposes `manager_count` and `has_framedonetv_irq` to display-integration code. It also declares `omap_init_vrfb()`, `omap_init_fb()`, and `omap_init_vout()`.

## Control Flow
There is no implementation here. The header exists to share minimal display-helper declarations between platform files.

## Dependencies
It includes `<linux/kernel.h>` for basic kernel types.

## Integration Points
`display.c`, `fb.c`, and `devices.c` use this header to coordinate helper-device registration and to interpret hwmod display attributes during reset handling.

## Risks
The interface is intentionally small. The main risk is that `struct omap_dss_dispc_dev_attr` must remain synchronized with whatever producer assigns `oh->dev_attr` for the DSS hwmod.

## Test/Build Signals
The build signal is successful compilation of the display helper files. There are no local runtime behaviors.
