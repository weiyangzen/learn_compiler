# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gp10b.c

## Purpose
- Registers GP10B ACR firmware loading using GM20B-style load paths and WPR handling.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `gp10b_acr_new`.
- Important tables/data include `gp10b_acr_load_fwif`, `gp10b_acr`, `gp10b_acr_fwif`.
- Declares firmware dependencies such as `nvidia/gp10b/acr/bl.bin`, `nvidia/gp10b/acr/ucode_load.bin`.

## Control Flow
- Chip files fill `nvkm_acr_func`/firmware-interface tables, then common ACR code calls their WPR parse/layout/build/patch/load hooks.
- LS firmware records are assembled, aligned into WPR, patched for final addresses, and booted by a high-secure Falcon image.

## Dependencies
- Includes `priv.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Coordinates with SEC2, PMU, Falcon firmware loading, memory allocation, and WPR protected-memory setup.
- Provides `nvkm_acr_bootstrap_falcons()` and managed-falcon queries used by other engine initialization paths.

## Risks
- WPR layout, patch offsets, and signature metadata must be exact because ACR protects falcon firmware before later engines can boot.
- Load/unload firmware fallbacks and chip-specific firmware names are easy to desynchronize across GPU generations.
- Runtime coverage requires the declared firmware files to be installed for the targeted GPU family.

## Test/Build Signals
- Build signals include ACR common code plus the selected chip-generation implementation and Falcon/NVFW helpers.
- Runtime signals include WPR allocation, firmware descriptor parsing, HS firmware boot, managed-falcon bootstrap, and suspend/resume reload behavior.
