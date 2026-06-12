# Research: sources/linux/drivers/video/fbdev/via/via_aux_sii164.c

## Purpose
This file probes for Silicon Image SiI 164 PanelLink DVI transmitters on VIA auxiliary I2C buses.

## Important APIs/Data Structures
It defines private `probe(struct via_aux_bus *bus, u8 addr)` and public `via_aux_sii164_probe()`. Detection compares a four-byte vendor/device ID sequence `{0x01, 0x00, 0x06, 0x00}` read from register `0x00`.

## Control Flow
The public probe loops over addresses `0x38` through `0x3F`. Each candidate reads four bytes; exact match logs discovery and registers a `struct via_aux_drv` named `"SiI 164 PanelLink Transmitter"`.

## Dependencies
It depends on `via_aux.h`, Linux allocation/header support, `memcmp()`, and I2C transfer support through `via_aux_read()`.

## Integration Points
`via_aux.c` invokes this probe for each display I2C bus. Successful registration records transmitter presence in the bus list but does not itself configure the transmitter or provide preferred modes.

## Risks
The file only detects devices and has no cleanup/configuration callbacks. Any compatible derivative with different ID bytes will be missed; any responder with matching bytes will be accepted.

## Test/Build Signals
Compile checks the public probe declaration. Runtime tests should scan all supported addresses on SiI164 hardware and verify no false discovery on empty buses.
