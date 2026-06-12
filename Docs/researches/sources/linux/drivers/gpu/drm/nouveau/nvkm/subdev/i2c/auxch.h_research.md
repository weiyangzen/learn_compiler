# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.h

## Purpose
Declares the common AUX channel contract used by generic I2C code and generation-specific AUX implementations.

## Important APIs/Data Structures
Defines `struct nvkm_i2c_aux_func` with hooks for transfer, monitoring, link control, init, and fini. Declares generic constructors/destructors and generation constructors `g94_i2c_aux_new`, `gf119_i2c_aux_new`, and `gm200_i2c_aux_new`, plus logging macros `AUX_ERR`, `AUX_DBG`, and `AUX_TRACE`.

## Control Flow
No runtime flow exists in the header. Implementations provide a function table, generic code constructs an AUX object, and display users call through the table.

## Dependencies
Includes `pad.h`, so AUX objects are tied to pad lifetime and pad mode arbitration.

## Integration Points
Used by `auxch.c`, generation-specific AUX source files, pad factories that create AUX channels, and base discovery code that registers AUX IDs.

## Risks
Function-table signature changes affect every AUX implementation. Logging macros rely on object relationships between AUX, pad, and subdev.

## Test/Build Signals
Compilation of all AUX implementations validates this header. Runtime signs are generation-specific AUX objects being created and transfer hooks invoked successfully.
