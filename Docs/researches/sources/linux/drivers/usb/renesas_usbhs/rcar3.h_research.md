# Research: sources/linux/drivers/usb/renesas_usbhs/rcar3.h

## Purpose

This header exposes R-Car Gen3 USBHS platform-info objects to the common driver.

## Important APIs/Data Structures

It declares `usbhs_rcar_gen3_plat_info` and `usbhs_rcar_gen3_with_pll_plat_info`, both as `extern const struct renesas_usbhs_platform_info`.

## Control Flow

The header has no runtime flow. It provides declarations used by `common.c` when building the OF compatible table.

## Dependencies

It includes `common.h` for the platform-info type and shared USBHS definitions.

## Integration Points

`common.c` includes this header and references both objects in its OF match table. `rcar3.c` defines the objects and their power callbacks.

## Risks

The declaration split is simple; risk is limited to stale declarations or missing object linkage if the Makefile no longer includes `rcar3.o`.

## Test/Build Signals

Build validation is no unresolved references to either Gen3 platform-info symbol and successful matching of Gen3 compatible entries in `common.c`.
