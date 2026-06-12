# Research: sources/linux/drivers/usb/renesas_usbhs/rcar2.h

## Purpose

This header exposes the R-Car Gen2 USBHS platform-info object to the common driver.

## Important APIs/Data Structures

It declares `extern const struct renesas_usbhs_platform_info usbhs_rcar_gen2_plat_info;` after including `common.h`.

## Control Flow

The header has no runtime control flow. It enables `common.c` to reference the Gen2 platform-info table defined in `rcar2.c` from its OF match table.

## Dependencies

The declaration depends on `struct renesas_usbhs_platform_info`, made visible through `common.h` and the Renesas USBHS platform header.

## Integration Points

`common.c` includes this header and assigns `&usbhs_rcar_gen2_plat_info` to R-Car Gen2 compatible entries. `rcar2.c` provides the definition.

## Risks

The header is intentionally minimal; mismatch between the declaration and definition would be caught at build/link time. Including `common.h` pulls in broad USBHS internal dependencies for a single extern.

## Test/Build Signals

Build validation is successful linking of `common.o` with `rcar2.o` and no unresolved `usbhs_rcar_gen2_plat_info` symbol.
