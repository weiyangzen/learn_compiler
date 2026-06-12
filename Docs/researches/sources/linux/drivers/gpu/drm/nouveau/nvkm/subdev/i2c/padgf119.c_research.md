# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgf119.c

## Purpose
Provides GF119 pad factory functions, selecting GF119 bus and AUX child constructors while reusing common pad behavior.

## Important APIs/Data Structures
Exports `gf119_i2c_pad_s_new` and `gf119_i2c_pad_x_new`. The pad function tables wire in GF119 I2C bus and AUX creation hooks.

## Control Flow
The base constructor creates shared or per-output pads through these factories. Child bus/AUX objects are then added according to BIOS DCB entry type.

## Dependencies
Depends on `pad.h`, `auxch.h`, and `bus.h`.

## Integration Points
Used by GF119/GF117 generation descriptors to connect BIOS CCB entries to hardware-specific bus/AUX objects.

## Risks
Wrong child constructor wiring causes later transfers to hit the wrong register layout. Shared-pad behavior must match BIOS `share` fields.

## Test/Build Signals
Runtime signals are successful bus/AUX creation and display probing on GF119-class hardware.
