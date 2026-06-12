# Research: sources/linux/drivers/gpu/drm/xe/xe_ttm_stolen_mgr.c

## Purpose
`xe_ttm_stolen_mgr.c` initializes and exposes a TTM memory manager for Intel stolen memory/DSM. It detects stolen-memory size and CPU/GPU offsets across discrete, modern integrated, and older x86 integrated platforms, then reuses the Xe VRAM manager implementation for allocation.

## Important APIs/Data Structures
The private `struct xe_ttm_stolen_mgr` embeds `struct xe_ttm_vram_mgr` and adds `io_base`, `stolen_base`, and an optional WC ioremap `mapping`. Public APIs are `xe_ttm_stolen_mgr_init()`, `xe_ttm_stolen_io_mem_reserve()`, `xe_ttm_stolen_cpu_access_needs_ggtt()`, `xe_ttm_stolen_io_offset()`, and `xe_ttm_stolen_gpu_offset()`.

## Control Flow
Initialization allocates the manager with `drmm_kzalloc()`, skips stolen support for SR-IOV VFs, then selects detection logic: BAR2 DSM for discrete, BAR2/GGC-derived DSM for graphics version 12.70+ integrated, and `intel_graphics_stolen_res` for older x86 integrated. Detectors carve out WOPCM and, where needed, platform-reserved DSM. If a non-zero size remains, `__xe_ttm_vram_mgr_init()` registers `XE_PL_STOLEN`; optional direct CPU mapping is created when a valid `io_base` exists and GGTT fallback is not required.

## Dependencies
The file depends on DRM managed allocation, TTM resource manager APIs, PCI BAR information, Xe MMIO register access, VRAM helpers, SR-IOV state, GT workarounds, and the shared VRAM manager. On x86 older-integrated detection depends on the external `intel_graphics_stolen_res`.

## Integration Points
TTM placement `XE_PL_STOLEN` is registered through the VRAM manager path. BO CPU access and TTM bus mapping use `xe_ttm_stolen_io_mem_reserve()` and `xe_ttm_stolen_io_offset()`. GPU PTE construction can use `xe_ttm_stolen_gpu_offset()` to account for DSM base. Older platforms may require BOs mapped through GGTT for CPU access.

## Risks
Incorrect BAR/DSM/WOPCM calculations can expose reserved memory or hide usable stolen memory. Older integrated paths require `XE_BO_FLAG_GGTT`; missing GGTT mapping returns `-EIO`. Direct mapping assumes contiguous TTM placement when deriving `mem->bus.addr`. Detection is platform-sensitive and guarded by warnings rather than broad fallback recovery.

## Test/Build Signals
Build coverage validates register and platform helpers. Runtime signals include DRM debug logs for stolen memory initialization, correct TTM manager presence for `XE_PL_STOLEN`, successful CPU mappings for stolen BOs, and no warnings from WOPCM/GGC/BAR bounds checks.
