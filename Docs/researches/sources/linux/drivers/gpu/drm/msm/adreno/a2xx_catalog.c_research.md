# Research: sources/linux/drivers/gpu/drm/msm/adreno/a2xx_catalog.c

## Purpose
`a2xx_catalog.c` declares the catalog entries for Adreno 2xx GPUs supported by the MSM DRM Adreno driver. It maps chip IDs to Adreno family/revision metadata, firmware filenames, GMEM size, inactivity timeout, and the A2xx GPU function table.

## Important APIs/Data Structures
- Static `a2xx_gpus[]` array of `struct adreno_info`.
- Entries cover A200, i.MX51 A200 with smaller GMEM, A220, and A225 for msm8960v3.
- Firmware slots use `ADRENO_FW_PM4` and `ADRENO_FW_PFP`.
- Each entry sets `.funcs = &a2xx_gpu_funcs`.
- `DECLARE_ADRENO_GPULIST(a2xx)` exports/registers the catalog list through the Adreno catalog mechanism.

## Control Flow
There is no dynamic control flow beyond static initialization. At driver initialization or GPU matching time, Adreno catalog code can consume the declared A2xx list to match a chip ID and retrieve firmware, GMEM, and operation callbacks.

## Dependencies
The file depends on `adreno_gpu.h` for `struct adreno_info`, chip ID macros, firmware enum slots, inactive-period defaults, and catalog declaration macros. It depends on `a2xx_gpu.h` for `a2xx_gpu_funcs`.

## Integration Points
The MSM Makefile builds this file as part of `adreno-y`. The broader Adreno device code uses the declared list to instantiate A2xx GPUs and load firmware such as `yamato_pm4.fw`, `yamato_pfp.fw`, `leia_pm4_470.fw`, `leia_pfp_470.fw`, `a225_pm4.fw`, and `a225_pfp.fw`.

## Risks
- Firmware names must match linux-firmware packaging; mismatches prevent GPU bring-up.
- The A225 entry notes only msm8960v3 support because v2 required special firmware, so broadening chip matching risks unsupported hardware.
- GMEM sizes are per variant; incorrect values affect memory allocation and rendering.
- Static catalog data has no local validation in this file.

## Test/Build Signals
Build signals include successful compilation into `adreno-y` and resolution of `DECLARE_ADRENO_GPULIST(a2xx)`. Runtime signals include chip-ID match for A2xx hardware, successful firmware loading, correct GMEM sizing, and A2xx GPU function dispatch.
