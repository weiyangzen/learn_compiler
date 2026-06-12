# Research: sources/linux/drivers/gpu/drm/i915/display/intel_wm.h

## Purpose

`intel_wm.h` declares the common i915 watermark API used by display atomic check, commit, initialization, readout, sanitization, diagnostics, and debugfs registration code.

## Important APIs/Data Structures

- Watermark lifecycle wrappers: `intel_update_watermarks()`, `intel_wm_compute()`, `intel_initial_watermarks()`, `intel_atomic_update_watermarks()`, `intel_optimize_watermarks()`, and `intel_compute_global_watermarks()`.
- Hardware state helpers: `intel_wm_get_hw_state()` and `intel_wm_sanitize()`.
- Plane rule helper: `intel_wm_plane_visible()`.
- Diagnostics and init: `intel_print_wm_latency()`, `intel_wm_init()`, and `intel_wm_debugfs_register()`.
- The header forward-declares i915 display, atomic, CRTC, and plane-state types.

## Control Flow

There is no implementation flow here. The declarations define an expected ordering: initialize the platform watermark backend, compute watermarks during atomic check, apply initial or atomic updates during commit, optionally optimize after the transition, read/sanitize state at driver load/resume, and register diagnostics through debugfs.

## Dependencies

The header depends only on Linux integer types and forward declarations. Implementations require platform-specific watermark function tables stored under `display->funcs.wm` and watermark state arrays under `display->wm`.

## Integration Points

Atomic modesetting, plane updates, platform initialization, hardware readout, debugfs, and display power-management code include this header. It intentionally hides the split between old i9xx-style watermarks and SKL+ watermark logic.

## Risks

The API hides backend optionality; callers may assume a function has meaningful effects even when the backend operation is absent. `intel_wm_plane_visible()` is part of the behavioral contract, so independent visibility checks in caller code can diverge from watermark computation.

## Test/Build Signals

Build should verify prototypes match `intel_wm.c`. Runtime signals include successful backend initialization, watermark computations on atomic commits, correct debugfs registration, and stable behavior on platforms using either i9xx or SKL watermark backends.
