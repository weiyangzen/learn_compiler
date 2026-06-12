# Research: sources/linux/include/linux/ulpi/regs.h

## Purpose
This header centralizes ULPI register addresses, set/clear address transformations, and bit definitions for USB PHY control.

## Important APIs/Data Structures
Important macros include `ULPI_SET`, `ULPI_CLR`, register offsets such as `ULPI_VENDOR_ID_LOW`, `ULPI_FUNC_CTRL`, `ULPI_IFC_CTRL`, `ULPI_OTG_CTRL`, interrupt registers, carkit registers, and bit masks for transceiver selection, opmode, reset, suspend, OTG VBUS/ID controls, and interrupt conditions.

## Control Flow
There is no executable control flow. Callers compose register addresses and bit masks for `ulpi_read`/`ulpi_write` sequences.

## Dependencies
The file assumes `BIT()` is available from included kernel context; it does not include a header itself.

## Integration Points
ULPI PHY drivers and USB controller glue use these constants during PHY identification, reset, OTG setup, interrupt configuration, and optional carkit behavior.

## Risks
Wrong bit combinations can reset or suspend the PHY, misconfigure line states, or drive VBUS/ID incorrectly. Missing local `BIT()` inclusion means include order must provide it.

## Test/Build Signals
Build failures expose missing macro dependencies. Runtime signals are PHY enumeration, vendor/product reads, OTG role behavior, and interrupt status handling.
