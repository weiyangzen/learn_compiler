# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv50.c

## Purpose
Creates NV50 pads and attaches NV50 bus creation support for BIOS-discovered CCB buses.

## Important APIs/Data Structures
Exports `nv50_i2c_pad_new` and a pad function table using the NV50 bus constructor.

## Control Flow
Base discovery calls the constructor, then creates NV50 bus children when DCB entries require an I2C bus.

## Dependencies
Depends on `pad.h` and `bus.h`.

## Integration Points
Used by the NV50 I2C descriptor and display probing paths that need DDC access.

## Risks
Wrong pad/bus pairing can make all DDC access fail on NV50 outputs. The file is concise but essential for link-time constructor availability.

## Test/Build Signals
Runtime signs are registered NV50 DDC adapters and successful EDID reads.
