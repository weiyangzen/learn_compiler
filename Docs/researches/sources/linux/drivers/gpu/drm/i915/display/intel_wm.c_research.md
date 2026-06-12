# Research: sources/linux/drivers/gpu/drm/i915/display/intel_wm.c

## Purpose

`intel_wm.c` is the common watermark dispatch and debugfs layer for i915 display. It forwards watermark computation/programming to platform-specific implementations, provides plane visibility rules used by watermark code, prints latency tables, initializes the correct watermark backend, and exposes debugfs latency override files.

## Important APIs/Data Structures

- Dispatch APIs: `intel_update_watermarks()`, `intel_wm_compute()`, `intel_initial_watermarks()`, `intel_atomic_update_watermarks()`, `intel_optimize_watermarks()`, `intel_compute_global_watermarks()`, `intel_wm_get_hw_state()`, and `intel_wm_sanitize()`.
- Visibility and diagnostics: `intel_wm_plane_visible()` and `intel_print_wm_latency()`.
- Initialization/debugfs: `intel_wm_init()` and `intel_wm_debugfs_register()`.
- Debugfs callbacks operate on primary, sprite, cursor, and SKL latency arrays in `display->wm`.
- Platform operations are accessed through `display->funcs.wm`.

## Control Flow

Most public functions are thin null-checked dispatchers. If the selected watermark backend provides an operation, the common wrapper invokes it; otherwise it returns success or no-ops. `intel_wm_plane_visible()` treats inactive CRTCs as invisible and treats cursor planes with a framebuffer as visible even if normal visibility state says otherwise.

Initialization selects `skl_wm_init()` for display version 9+ and `i9xx_wm_init()` otherwise. Debugfs show paths lock all modesets, choose the relevant latency array, scale raw units to tenths of a microsecond, and print each level. Debugfs write parses exactly `display->wm.num_levels` values, locks modesets, and replaces the selected latency array.

## Dependencies

The file depends on debugfs/seq_file helpers, DRM print and modeset locking, platform watermark backends (`i9xx_wm.h`, `skl_watermark.h`), display core/types, and plane/CRTC state.

## Integration Points

Atomic check and commit code use the compute/update/optimize wrappers. Driver initialization calls `intel_wm_init()` after platform detection. Debugfs registration exposes latency knobs used for diagnostics and stress testing. VRR prefill code uses watermark latency through the SKL watermark layer rather than directly through this file.

## Risks

Because this file dispatches through optional function pointers, missing backend initialization can silently turn important operations into no-ops. Debugfs latency writes alter global display timing assumptions and can provoke underruns if set too low. Cursor visibility is intentionally conservative; changing it can break fast cursor update assumptions. The latency unit conversion differs by generation and level, so diagnostics can be misleading if the generation checks drift from backend encoding.

## Test/Build Signals

Build signals include successful compilation with both i9xx and SKL watermark backends. Runtime signals include watermark compute/update callbacks firing during atomic commits, no FIFO underruns, sane debugfs latency output, successful latency override parsing, and correct behavior across gen9+ and older platforms.
