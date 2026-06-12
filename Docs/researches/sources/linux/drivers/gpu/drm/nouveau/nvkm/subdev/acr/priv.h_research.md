# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/acr/priv.h

## Purpose
- Defines private ACR firmware-interface, high-secure firmware, low-secure firmware, and WPR build contracts shared by ACR implementations.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `gm200_acr_nofw`, `gm20b_acr_load`, `gp102_acr_load`, `gm200_acr_wpr_parse`, `gm200_acr_wpr_layout`, `gm200_acr_wpr_build`, `gm200_acr_wpr_patch`, `gm200_acr_wpr_check`, `gm200_acr_wpr_build_lsb_tail`, `gm200_acr_init`, plus 18 more.
- Important local types include `struct nvkm_acr_fwif`, `struct nvkm_acr_func`, `struct nvkm_acr_hsfw`, `struct nvkm_acr_hsf_fwif`, `struct nvkm_acr_lsf`, `enum nvkm_acr_hsf_id`.

## Control Flow
- This header has no standalone runtime flow; it shapes compilation by declaring state, callback tables, and helper prototypes used by companion C files.
- Control passes through whichever implementation installs the declared callbacks or includes the declared data.

## Dependencies
- Includes `subdev/acr.h`.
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
