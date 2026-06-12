# Research: sources/linux/drivers/video/fbdev/via/via_aux_vt1625.c

## Purpose
This file probes for VIA VT1625(M) HDTV encoder devices attached to a VIA display I2C bus.

## Important APIs/Data Structures
It defines private `probe()` and public `via_aux_vt1625_probe()`, registering a `struct via_aux_drv` named `"VT1625(M) HDTV Encoder"` on detection.

## Control Flow
The public probe tries addresses `0x20` and `0x21`. Each attempt reads register `0x1B`; value `0x50` identifies the VT1625, triggering a discovery log and aux driver registration.

## Dependencies
It depends on `via_aux.h` and the bus adapter stored in `struct via_aux_bus`.

## Integration Points
`via_aux.c` invokes this before older VT1622/VT1621 probes. Success adds a node to the bus driver list but does not expose mode or cleanup callbacks.

## Risks
Like the other TV encoder probes, this is detection-only and based on one byte. It cannot distinguish variants beyond the tested ID value and does not program TV standards.

## Test/Build Signals
Build requires the public probe declaration to match. Runtime tests should confirm detection at both valid addresses and absence of registration on unrelated I2C devices.
