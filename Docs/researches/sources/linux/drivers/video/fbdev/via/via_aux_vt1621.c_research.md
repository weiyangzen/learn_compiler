# Research: sources/linux/drivers/video/fbdev/via/via_aux_vt1621.c

## Purpose
This file probes for VIA VT1621(M) TV encoder devices on an auxiliary I2C bus.

## Important APIs/Data Structures
It exposes `via_aux_vt1621_probe(struct via_aux_bus *bus)` and registers a `struct via_aux_drv` named `"VT1621(M) TV Encoder"` when detection succeeds.

## Control Flow
The probe reads register `0x1B` at address `0x20`; value `0x02` identifies the encoder. On match it logs discovery and appends the driver to the aux bus list.

## Dependencies
It uses `via_aux.h` for bus/driver structures, `via_aux_read()`, and `via_aux_add()`.

## Integration Points
`via_aux.c` calls this after newer VT162x probes. The registration records TV encoder presence for the bus, though this file does not supply mode, cleanup, or programming callbacks.

## Risks
Detection uses one byte at one address, which can miss alternate-address wiring and can false-match unusual devices. Lack of configuration limits the value to discovery/logging.

## Test/Build Signals
Build validates the public symbol. Runtime testing needs a VT1621-equipped board and should check that only address `0x20` is accepted and that empty buses remain quiet.
