# Research: sources/linux/drivers/media/pci/mantis/hopper_vp3028.h

## Purpose
Declares VP-3028 card identity and exposes its hardware configuration to the Hopper card driver.

## Important APIs/Data Structures
Defines `MANTIS_VP_3028_DVB_T` with value `0x0028` and declares `extern struct mantis_hwconfig vp3028_config`.

## Control Flow
No executable flow is present. It is a card descriptor header.

## Dependencies
Includes `mantis_common.h` for `struct mantis_hwconfig`.

## Integration Points
Included by `hopper_cards.c` to reference the VP-3028 config and by `hopper_vp3028.c` to publish the matching definition.

## Risks
The device ID macro must match PCI driver data/table expectations. A mismatched extern definition would break module linkage.

## Test/Build Signals
Build with `CONFIG_DVB_HOPPER` validates the extern definition. Runtime probe of VP-3028 hardware validates the ID/config association.
