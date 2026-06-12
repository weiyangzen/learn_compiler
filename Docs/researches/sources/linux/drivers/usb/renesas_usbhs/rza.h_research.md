# Research: sources/linux/drivers/usb/renesas_usbhs/rza.h

## Purpose

This header exposes RZ-family USBHS platform-info objects to the common Renesas USBHS driver.

## Important APIs/Data Structures

It declares `usbhs_rza1_plat_info`, `usbhs_rza2_plat_info`, and `usbhs_rzg2l_plat_info` as external `struct renesas_usbhs_platform_info` objects.

## Control Flow

The header has no runtime flow. It provides declarations used by `common.c` to populate OF match data for RZ/A1, RZ/A2, and RZ/G2L-family compatibles.

## Dependencies

It includes `common.h` for the platform-info type and shared USBHS driver definitions.

## Integration Points

`rza.c` defines the RZ/A1 object covered by this work item. Other compiled objects define the RZ/A2 and RZ/G2L objects referenced by `common.c` and this header. The Makefile links the related SoC object files into `renesas_usbhs.o`.

## Risks

The header declares symbols defined across multiple SoC files, so Makefile/object-list drift can produce link failures. Including `common.h` for only extern declarations broadens dependencies.

## Test/Build Signals

Build validation is successful linking of all declared RZ platform-info symbols and successful compilation of `common.c`'s OF match table references.
