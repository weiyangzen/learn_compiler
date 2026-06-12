# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/priv.h

## Purpose
Defines private NVDEC function and firmware-interface structures plus the shared constructor declaration.

## Important APIs/Data Structures
`struct nvkm_nvdec_func` holds a Falcon function pointer and an `sclass` array. `struct nvkm_nvdec_fwif` holds version, loader callback, and function table. The header declares `gm107_nvdec_fwif[]` and `nvkm_nvdec_new_()`.

## Control Flow
Generation files pass a firmware-interface array to `nvkm_nvdec_new_()`, which selects an entry through `nvkm_firmware_load()`.

## Dependencies
Includes `<engine/nvdec.h>`.

## Integration Points
Local private ABI between NVDEC base and generation-specific files.

## Risks
Firmware-interface semantics must remain consistent with `nvkm_firmware_load()`. Struct changes affect all NVDEC generations.

## Test/Build Signals
Compilation of NVDEC base and generation files validates this header.
