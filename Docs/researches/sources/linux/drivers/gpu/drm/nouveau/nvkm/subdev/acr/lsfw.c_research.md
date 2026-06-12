# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/acr/lsfw.c

## Purpose
- Loads, owns, and translates low-secure firmware metadata into ACR-managed LSF records used to build WPR images.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_acr_lsfw_del`, `nvkm_acr_lsfw_del_all`, `nvkm_acr_lsfw_get`, `nvkm_acr_lsfw_add`, `nvkm_acr_lsfw_load_sig_image_desc_`, `nvkm_acr_lsfw_from_desc`, `nvkm_acr_lsfw_load_sig_image_desc`, `nvkm_acr_lsfw_load_sig_image_desc_v1`, `nvkm_acr_lsfw_load_sig_image_desc_v2`, `nvkm_acr_lsfw_load_bl_inst_data_sig`, plus 1 more.
- Important tables/data include `_inst`, `_data`.

## Control Flow
- Chip files fill `nvkm_acr_func`/firmware-interface tables, then common ACR code calls their WPR parse/layout/build/patch/load hooks.
- LS firmware records are assembled, aligned into WPR, patched for final addresses, and booted by a high-secure Falcon image.

## Dependencies
- Includes `priv.h`, `core/falcon.h`, `core/firmware.h`, `nvfw/fw.h`, `nvfw/ls.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Coordinates with SEC2, PMU, Falcon firmware loading, memory allocation, and WPR protected-memory setup.
- Provides `nvkm_acr_bootstrap_falcons()` and managed-falcon queries used by other engine initialization paths.

## Risks
- WPR layout, patch offsets, and signature metadata must be exact because ACR protects falcon firmware before later engines can boot.
- Load/unload firmware fallbacks and chip-specific firmware names are easy to desynchronize across GPU generations.

## Test/Build Signals
- Build signals include ACR common code plus the selected chip-generation implementation and Falcon/NVFW helpers.
- Runtime signals include WPR allocation, firmware descriptor parsing, HS firmware boot, managed-falcon bootstrap, and suspend/resume reload behavior.
