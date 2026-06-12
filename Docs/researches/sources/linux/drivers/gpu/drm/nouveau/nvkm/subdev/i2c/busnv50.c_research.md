# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv50.c

## Purpose
Implements NV50-generation I2C bus operations with an init hook and VGA-aware register access for NV50 DDC lines.

## Important APIs/Data Structures
Defines `struct nv50_i2c_bus`, SCL/SDA drive and sense callbacks, `nv50_i2c_bus_init`, a function table, and `nv50_i2c_bus_new`.

## Control Flow
Construction stores the hardware drive selector. Init prepares the selected bus. Generic bit-bang transfer toggles lines through the callbacks and relies on pad acquire/release for ownership.

## Dependencies
Depends on `bus.h`, `subdev/vga.h`, and Nouveau MMIO/VGA accessors.

## Integration Points
Used by NV50 pad constructors for BIOS CCB buses, feeding Linux I2C adapters registered by `bus.c`.

## Risks
NV50 line-state programming differs from NV04/NV4E. Incorrect init can leave lines in a bad mode before display probing begins.

## Test/Build Signals
Runtime signal is stable DDC traffic on NV50 hardware, particularly during early VBIOS/display initialization.
