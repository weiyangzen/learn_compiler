# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv04.c

## Purpose
Creates NV04 legacy pads and attaches NV04 bus creation support for early bit-banged I2C buses.

## Important APIs/Data Structures
Exports `nv04_i2c_pad_new` with a pad function table that supports NV04-style bus creation.

## Control Flow
Base discovery calls this constructor for NV04 CCB entries, then creates NV04 buses under the returned pad as needed.

## Dependencies
Depends on `pad.h` and `bus.h`.

## Integration Points
Used by the NV04 I2C generation descriptor and legacy display DDC probing.

## Risks
The pad has limited functionality; advertising unsupported AUX or newer bus hooks would break discovery. Legacy register access is delegated to the bus layer.

## Test/Build Signals
Runtime signal is successful creation of NV04 I2C adapters and EDID reads on old boards.
