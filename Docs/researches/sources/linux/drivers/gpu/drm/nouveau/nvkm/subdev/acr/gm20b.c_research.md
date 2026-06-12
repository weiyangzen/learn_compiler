# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gm20b.c

## Purpose
- Implements GM20B ACR loading, WPR allocation through PMU-secured memory, and HS firmware bootloader descriptor setup.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `gm20b_acr_wpr_alloc`, `gm20b_acr_hsfw_load_bld`, `gm20b_acr_load_setup`, `gm20b_acr_load`, `gm20b_acr_new`.
- Important tables/data include `hsdesc`, `gm20b_acr_load_0`, `gm20b_acr_load_fwif`, `gm20b_acr`, `gm20b_acr_fwif`.
- Declares firmware dependencies such as `nvidia/gm20b/acr/bl.bin`, `nvidia/gm20b/acr/ucode_load.bin`.

## Control Flow
- Chip files fill `nvkm_acr_func`/firmware-interface tables, then common ACR code calls their WPR parse/layout/build/patch/load hooks.
- LS firmware records are assembled, aligned into WPR, patched for final addresses, and booted by a high-secure Falcon image.

## Dependencies
- Includes `priv.h`, `core/firmware.h`, `core/memory.h`, `subdev/mmu.h`, `subdev/pmu.h`, `nvfw/acr.h`, `nvfw/flcn.h`.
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
