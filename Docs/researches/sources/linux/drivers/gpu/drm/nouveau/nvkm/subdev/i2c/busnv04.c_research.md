# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv04.c

## Purpose
Implements NV04-era I2C bus drive/sense operations, including VGA register access required by older hardware.

## Important APIs/Data Structures
Defines `struct nv04_i2c_bus`, SCL/SDA drive and sense callbacks, a bus function table, and `nv04_i2c_bus_new` that accepts separate drive and sense register selectors.

## Control Flow
The generic bus layer constructs the object from BIOS CCB drive/sense fields. Bit-bang transfer code then toggles and samples bus lines through the NV04-specific callbacks.

## Dependencies
Depends on `bus.h` and `subdev/vga.h` for legacy VGA indexed register access.

## Integration Points
Used by NV04 pad construction and by base BIOS discovery for `DCB_I2C_NV04_BIT` entries.

## Risks
Legacy VGA access is sensitive to lock/order assumptions. Wrong drive/sense indexes can access the wrong DDC lines or collide with VGA state.

## Test/Build Signals
Runtime validation is successful DDC/EDID reads on NV04-style buses and no stuck-line timeouts from the bit-bang engine.
