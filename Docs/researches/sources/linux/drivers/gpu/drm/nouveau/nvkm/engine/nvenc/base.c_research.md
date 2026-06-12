# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/base.c

## Purpose
Implements shared NVENC engine construction, firmware-interface selection, and Falcon setup.

## Important APIs/Data Structures
`nvkm_nvenc_dtor()` destroys the embedded Falcon. `nvkm_nvenc` is the base `nvkm_engine_func`. `nvkm_nvenc_new_()` allocates `struct nvkm_nvenc`, constructs the engine, loads a firmware interface, stores `func`, and constructs the Falcon at address `0`.

## Control Flow
Generation constructors call `nvkm_nvenc_new_()`. The base constructor allocates, calls `nvkm_engine_ctor()`, selects firmware through `nvkm_firmware_load()`, and calls `nvkm_falcon_ctor()`.

## Dependencies
Includes `priv.h` and `<core/firmware.h>`. Depends on allocation, engine, firmware, and Falcon helpers.

## Integration Points
Used by GM107 and TU102 NVENC wrappers.

## Risks
Firmware-load failure maps to `-ENODEV`. Falcon base address is fixed at `0` for this implementation.

## Test/Build Signals
Runtime signal is successful firmware-interface selection and Falcon construction.
