# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/priv.h

## Purpose
`priv.h` defines the private GSP subdevice interface, firmware-interface records, firmware module macros, chip hooks, and RM lifecycle declarations.

## Important APIs/Data Structures
`struct nvkm_gsp_fwif` maps firmware loader IDs to load callbacks, `nvkm_gsp_func`, RM API tables, and version strings. `struct nvkm_gsp_func` carries Falcon functions, FWSEC hooks, signature section names, booter/FWSEC-SB constructors, lifecycle callbacks, reset, heap sizing, and RM GPU metadata. `NVKM_GSP_FIRMWARE_BOOTER` and `NVKM_GSP_FIRMWARE_FMC` declare required firmware blobs.

## Control Flow
There is no direct flow. `base.c` consumes firmware-interface arrays to select a usable implementation, then dispatches lifecycle calls through `nvkm_gsp_func`.

## Dependencies
It depends on `<subdev/gsp.h>` and `<rm/gpu.h>`, plus declarations from other GSP and RM source files.

## Integration Points
This is the central private contract among GSP chip files, firmware security code, TU102/GA102/GH100 boot paths, and R535/R570 RM support.

## Risks
The function table is wide and mostly unchecked at compile time. Missing callbacks fail only on affected firmware paths. Firmware declaration macros must match real firmware paths and version strings.

## Test/Build Signals
Build signal is successful compilation of every GSP variant against the declarations. Runtime signals include firmware selection, GSP boot, RM init/fini, and suspend/resume using expected callbacks.
