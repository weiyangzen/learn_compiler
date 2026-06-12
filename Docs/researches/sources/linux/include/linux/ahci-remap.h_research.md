# Research: sources/linux/include/linux/ahci-remap.h

## Purpose
This header defines constants and offset helpers for AHCI remapped devices, such as remapped NVMe-like functions behind an AHCI controller.

## Important APIs/Data Structures
It defines AHCI vendor-specific capability offsets, remap capability and device class code offsets, per-remap region offset/size, maximum remap count, and inline helpers `ahci_remap_dcc()` and `ahci_remap_base()`.

## Control Flow
Drivers iterate remap indices, read device class codes at computed offsets, and map per-device register windows from computed bases.

## Dependencies
It depends on `linux/sizes.h` for `SZ_16K`.

## Integration Points
AHCI/PCI storage code uses it when handling controllers exposing remapped child devices.

## Risks
Offset arithmetic is hardware-contract sensitive. Iteration must stay below `AHCI_MAX_REMAP` to avoid probing undefined regions.

## Test/Build Signals
Signals include build coverage in AHCI remap-capable drivers and runtime discovery of remapped devices on supported controllers.
