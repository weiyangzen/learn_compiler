# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/priv.h

## Purpose
Defines private NVENC function and firmware-interface structures plus the shared constructor declaration.

## Important APIs/Data Structures
`struct nvkm_nvenc_func` holds a Falcon function pointer. `struct nvkm_nvenc_fwif` holds version, loader callback, and function table. The header declares `gm107_nvenc_fwif[]` and `nvkm_nvenc_new_()`.

## Control Flow
Generation files pass a firmware-interface array to the shared constructor, which selects an entry with `nvkm_firmware_load()`.

## Dependencies
Includes `<engine/nvenc.h>`.

## Integration Points
Private ABI between NVENC base and generation files.

## Risks
Struct or prototype changes affect all NVENC generation wrappers.

## Test/Build Signals
Compilation of NVENC base, GM107, and TU102 files validates the declarations.
