# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv4e.c

## Purpose
Implements NV4E-style I2C bus drive/sense operations using a single drive index for newer-than-NV04 but pre-NV50 hardware paths.

## Important APIs/Data Structures
Defines `struct nv4e_i2c_bus`, SCL/SDA drive and sense callbacks, a function table, and `nv4e_i2c_bus_new`.

## Control Flow
Base discovery creates this bus for compatible DCB entries. The generic bit-bang engine invokes the callbacks to perform I2C transfers.

## Dependencies
Depends on `bus.h` and Nouveau MMIO helpers through the device attached to the bus pad.

## Integration Points
Used by NV4E pad code and any generation whose pad function table routes `bus_new_4` to `nv4e_i2c_bus_new`.

## Risks
Hardware register encodings for line state and output enable must be exact. There is little local error handling beyond what bit-bang transfer detects.

## Test/Build Signals
Functional EDID reads and absence of SCL/SDA timeout logs validate the implementation on NV4E-class boards.
