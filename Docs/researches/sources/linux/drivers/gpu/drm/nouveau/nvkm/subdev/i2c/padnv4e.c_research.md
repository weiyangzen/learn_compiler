# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv4e.c

## Purpose
Creates NV4E pads and attaches NV4E bus creation support.

## Important APIs/Data Structures
Exports `nv4e_i2c_pad_new` with a pad function table that routes `bus_new_4` to the NV4E bus implementation.

## Control Flow
The common base parser creates one pad per matching CCB entry, then uses its bus hook to instantiate a bit-banged I2C bus.

## Dependencies
Depends on `pad.h` and `bus.h`.

## Integration Points
Used by the NV4E I2C descriptor to expose DDC buses through the generic I2C adapter layer.

## Risks
As with other small pad factory files, risk is mostly incorrect hook selection or ID handling that prevents bus creation.

## Test/Build Signals
Runtime validation is expected I2C adapter registration and monitor detection on NV4E-class GPUs.
