# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.h

## Purpose
Declares the common I2C bus contract for generic bus code and generation-specific bus implementations.

## Important APIs/Data Structures
Defines `struct nvkm_i2c_bus_func` with drive/sense, init/fini, and transfer hooks. Declares constructors for generic and generation-specific buses, `nvkm_i2c_bit_xfer`, and bus logging macros.

## Control Flow
The header only establishes interfaces. Pad code calls generation constructors, generic bus code invokes function-table hooks, and bit-bang code calls drive/sense callbacks.

## Dependencies
Includes `pad.h`, binding bus lifetime and mode arbitration to the pad layer.

## Integration Points
Used by every bus implementation in this subset and by base discovery when constructing bus objects from BIOS CCB entries.

## Risks
Function-table changes require coordinated updates across all bus generations. The constructor signatures encode which hardware fields are needed by NV04 versus NV4E/NV50/GF119-style buses.

## Test/Build Signals
Compilation of bus implementations validates declarations. Runtime signal is correct creation and transfer behavior for all BIOS-described CCB buses.
