# Research: sources/linux/drivers/video/fbdev/via/via_aux_ch7301.c

## Purpose
This file probes for Chrontel CH7301 DVI transmitters on a VIA auxiliary I2C bus.

## Important APIs/Data Structures
It defines a private `probe(struct via_aux_bus *bus, u8 addr)` helper and public `via_aux_ch7301_probe(struct via_aux_bus *bus)`. The probe uses a temporary `struct via_aux_drv` with name `"CH7301 DVI Transmitter"`.

## Control Flow
The public probe tries addresses `0x75` and `0x76`. Each attempt reads register `0x4B`; only value `0x17` is accepted, after which the driver logs discovery and registers the aux driver with `via_aux_add()`.

## Dependencies
It depends on Linux slab declarations through includes and `via_aux.h` for I2C read and aux registration helpers.

## Integration Points
`via_aux.c` calls this probe as part of every aux bus discovery pass. A successful registration contributes to the bus driver list, although this file does not expose a preferred mode or cleanup hook.

## Risks
Detection is based on a single register value, so false positives are possible if another device responds similarly at those addresses. No configuration or power-management support is provided.

## Test/Build Signals
Build requires `via_aux_ch7301_probe()` to match the declaration in `via_aux.h`. Runtime validation needs a CH7301-equipped board and confirms the log message and aux registration on the expected address.
