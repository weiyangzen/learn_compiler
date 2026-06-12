# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/base.c

## Purpose
Implements shared NVDEC engine construction, firmware-interface selection, and Falcon setup.

## Important APIs/Data Structures
`nvkm_nvdec_dtor()` destroys the embedded Falcon. `nvkm_nvdec` is the base `nvkm_engine_func`. `nvkm_nvdec_new_()` allocates `struct nvkm_nvdec`, constructs the engine, loads a firmware interface, stores `func`, and constructs the Falcon at a caller-provided address.

## Control Flow
Generation constructors call `nvkm_nvdec_new_()` with a firmware-interface table and address. The base constructor allocates, runs `nvkm_engine_ctor()`, calls `nvkm_firmware_load()`, then calls `nvkm_falcon_ctor()`.

## Dependencies
Includes `priv.h` and `<core/firmware.h>`. Depends on engine, firmware, allocation, and Falcon helpers.

## Integration Points
Used by GM107, TU102, and GA102 NVDEC wrappers. The firmware interface table controls whether firmware-backed or no-firmware paths are selected.

## Risks
Firmware-load failure maps to `-ENODEV`. If engine construction succeeds but later steps fail, callers must handle partially allocated objects through normal probe cleanup.

## Test/Build Signals
Runtime signals include firmware-interface selection and successful Falcon construction at the requested base address.
