# Research: sources/linux/drivers/gpu/drm/i915/i915_edram.c

## Purpose
This file detects eDRAM presence and size for platforms where eDRAM affects caching and write-through behavior. It reads the hardware capability register and stores the detected size in `drm_i915_private::edram_size_mb`.

## Important APIs/Data Structures
- `i915_edram_detect()` is the exported detection routine.
- `gen9_edram_size_mb()` computes size from `HSW_EDRAM_CAP` bank, way, and set fields.
- `i915->edram_size_mb` is the stored result later used by `HAS_EDRAM()` and `HAS_WT()`.

## Control Flow
Detection exits immediately for platforms older than Haswell/Broadwell and pre-gen9 unsupported paths. It reads `HSW_EDRAM_CAP` through forcewake-safe uncore access. If `EDRAM_ENABLED` is not set, detection stops. Pre-gen9 platforms lack the needed size fields, so the code assumes 128 MB. Gen9 and newer compute size with static way/set lookup tables and the register's bank count. A successful detection logs the size.

## Dependencies
The file depends on platform macros from `i915_drv.h`, uncore register access, eDRAM register definitions in `i915_reg.h`, and DRM logging.

## Integration Points
`i915_driver_hw_probe()` calls this before DMA setup and GGTT probing. Later feature macros and cache/PAT decisions use `edram_size_mb` to decide whether eDRAM and write-through caching are available.

## Risks
The register must be read after MMIO is available but before users of `HAS_EDRAM()`. Pre-gen9 size is hard-coded to 128 MB because capability bits are unavailable. Incorrect platform gating can either miss eDRAM or read invalid registers.

## Test/Build Signals
Build coverage checks register macros and the header declaration. Runtime signals include a "Found ...MB of eDRAM" log on supported hardware and correct `HAS_EDRAM()` behavior for cache-policy paths.
