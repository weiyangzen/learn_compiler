# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/acr/base.c

## Purpose
- Implements the common ACR subdevice lifecycle, high-secure firmware boot, WPR build/load/unload sequencing, and managed-falcon bootstrap dispatch.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_acr_hsfw_find`, `nvkm_acr_hsfw_boot`, `nvkm_acr_rtos`, `nvkm_acr_unload`, `nvkm_acr_load`, `nvkm_acr_reload`, `nvkm_acr_bootstrap_falcons`, `nvkm_acr_managed_falcon`, `nvkm_acr_fini`, `nvkm_acr_init`, plus 4 more.
- Important tables/data include `nvkm_acr`.

## Control Flow
- Load flow finds HS firmware, prepares WPR content through function-table hooks, boots the loader, and marks ACR loaded.
- Suspend/resume flow unloads or reloads managed firmware and `nvkm_acr_bootstrap_falcons()` dispatches bootstrap requests to the selected owner.

## Dependencies
- Includes `priv.h`, `core/firmware.h`, `core/memory.h`, `subdev/mmu.h`, `subdev/gsp.h`, `subdev/pmu.h`, `engine/sec2.h`, `engine/nvdec.h`.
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
