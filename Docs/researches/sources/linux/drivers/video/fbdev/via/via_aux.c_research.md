# Research: sources/linux/drivers/video/fbdev/via/via_aux.c

## Purpose
`via_aux.c` provides the discovery and lifetime manager for auxiliary display devices reachable over VIA display I2C buses, including EDID, LVDS transmitters, DVI transmitters, and TV encoders.

## Important APIs/Data Structures
It implements `via_aux_probe()`, `via_aux_free()`, and `via_aux_get_preferred_mode()`. It operates on `struct via_aux_bus` and a list of `struct via_aux_drv` nodes defined in `via_aux.h`.

## Control Flow
`via_aux_probe()` allocates a bus object, stores the adapter, initializes the driver list, then calls each known probe routine in a fixed order: EDID, VT1636, VT1632, VT1631, VT1625, VT1622, VT1621, SiI164, and CH7301. Free walks the registered driver list, invokes optional cleanup, unlinks nodes, frees private data, and frees the bus. Preferred-mode lookup walks all drivers and returns the last non-NULL preferred mode reported.

## Dependencies
It depends on Linux slab allocation and `via_aux.h`; individual probes depend on I2C transfer helpers through `via_aux_read()`.

## Integration Points
`viafbdev.c` probes buses 0x26, 0x31, and sometimes 0x2C and uses preferred EDID modes when no mode parameter is supplied. Device-specific `via_aux_*` files register drivers through `via_aux_add()`.

## Risks
Preferred mode selection overwrites earlier modes as it iterates, so list ordering matters. Probe failures are silent by design. Dynamic EDID changes are only partially handled because the EDID driver is always added but not periodically refreshed here.

## Test/Build Signals
Build requires all declared probe functions. Runtime tests should connect displays with EDID on each bus and verify `parse_mode()` defaults to the expected preferred mode.
