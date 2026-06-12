# Research: sources/linux/drivers/gpu/drm/i915/i915_drv.h

## Purpose
This is the central private i915 driver header. It defines `struct drm_i915_private`, core memory-management and platform-state containers, common conversion helpers, and a large set of platform/feature macros used throughout the driver.

## Important APIs/Data Structures
- `struct drm_i915_private` embeds `struct drm_device` first and holds display, params, device/runtime info, caps, stolen memory, uncore, vGPU, GVT, GMCH, UABI engines, sideband locks, workqueues, GEM memory state, eDRAM size, GPU error state, runtime PM, perf, hwmon, GT array, media GT, GEM contexts/mmap singleton, frontbuffer lock, PXP, overlay, PMU, TTM device, and selftest state.
- `struct i915_dsm` describes stolen memory resources and usable size.
- `struct i915_gem_mm` tracks stolen allocator state, object lists, free work, regions, notifiers, shrinker, and shrink accounting.
- `struct i915_virtual_gpu` stores vGPU active/capability and saved initial state.
- Conversion helpers include `to_i915()`, `kdev_to_i915()`, `pdev_to_i915()`, and `to_gt()`.
- Feature/platform macros include `INTEL_INFO()`, `RUNTIME_INFO()`, `GRAPHICS_VER()`, `MEDIA_VER()`, `IS_PLATFORM()`, `IS_SUBPLATFORM()`, many `IS_*` platform aliases, and `HAS_*` capability predicates.

## Control Flow
The header has no runtime control flow beyond inline predicates. It enforces a model where device facts are read through `INTEL_INFO()` and mutable/probed facts through `RUNTIME_INFO()`. Platform predicates compute bit positions in `runtime_info.platform_mask`, while subplatform predicates test encoded subplatform bits. Feature macros combine static device info, runtime info, config options, and probed fields such as `edram_size_mb`.

## Dependencies
It includes i915 UAPI, PCI, PM QoS, TTM, GEM context/shrinker/stolen headers, GT engine/types/LMEM/workaround/uC headers, DRM client, GEM, GPU error, params, perf, scheduler, utilities, device info, memory-region, runtime-PM, stepping, and uncore headers. Because this header is broadly included, any include expansion affects a large build surface.

## Integration Points
Nearly every i915 subsystem consumes `struct drm_i915_private` and platform macros from this file. Probe fills device/runtime info and subsystem pointers. GEM uses `mm`, `gem`, workqueues, frontbuffer state, and memory regions. GT code uses `gt[]`, `media_gt`, uncore, and caps. Display depends on the embedded display pointer and many platform macros. Error handling stores `i915_gpu_error` here.

## Risks
This header is highly coupled and performance-sensitive at compile time. Layout is also important: comments and static assertions require the display pointer to follow the DRM member for display-member access patterns. Platform macros must match `intel_device_info` encoding; mistakes can silently enable wrong hardware paths. The UABI engine union changes representation during initialization, so callers must use the right iterator for the phase.

## Test/Build Signals
All i915 builds exercise this header. Useful validation includes compile coverage across old/new platforms, integrated/discrete configs, PXP/uC options, selftests, and runtime probe on platforms using specific feature macros. Static assertions and `BUILD_BUG_ON()` checks catch some platform-mask and GEM assumptions.
