# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dbuf_bw.c

## Purpose
This file tracks display data-buffer bandwidth pressure and derives a minimum CDCLK requirement from active plane DDB allocations on DISPLAY_VER >= 9 platforms. It stores the bandwidth model as an i915 global atomic state object so CDCLK recalculation can be triggered when DBUF bandwidth demand changes across an atomic commit.

## Important APIs and Data Structures
- `struct intel_dbuf_bw` stores per-DBUF-slice `max_bw[]` and an `active_planes[]` bitmask.
- `struct intel_dbuf_bw_state` wraps `struct intel_global_state` and stores one `intel_dbuf_bw` entry per pipe.
- Public helpers include `to_intel_dbuf_bw_state()`, `intel_atomic_get_old_dbuf_bw_state()`, `intel_atomic_get_new_dbuf_bw_state()`, `intel_atomic_get_dbuf_bw_state()`, `intel_dbuf_bw_min_cdclk()`, `intel_dbuf_bw_calc_min_cdclk()`, `intel_dbuf_bw_update_hw_state()`, `intel_dbuf_bw_crtc_disable_noatomic()`, and `intel_dbuf_bw_init()`.
- Local helpers compare old/new DBUF bandwidth state and calculate per-plane/per-CRTC DBUF bandwidth from DDB entries and plane data rates.

## Control Flow
- `skl_crtc_calc_dbuf_bw()` clears a pipe's DBUF bandwidth model, returns for inactive CRTCs, then walks planes on the CRTC and skips cursors because they are assumed too small to be bandwidth bottlenecks.
- For each non-cursor plane, `skl_plane_calc_dbuf_bw()` maps the plane's DDB allocation to DBUF slices, records the maximum data rate per slice, and marks the plane active on those slices; pre-DISPLAY_VER 11 code also accounts for Y-plane DDB.
- `intel_dbuf_bw_calc_min_cdclk()` exits on pre-gen9 display versions, recalculates old/new per-CRTC bandwidth for CRTCs in the atomic state, obtains the global DBUF BW state only when something changed, updates the changed pipe entry, locks global state if the aggregate state changed, and calls `intel_cdclk_update_dbuf_bw_min_cdclk()` with old/new minimum CDCLK values.
- `intel_dbuf_bw_min_cdclk()` walks each DBUF slice across all pipes, multiplies the slice's maximum plane bandwidth by the number of active planes using that slice, keeps the maximum aggregate slice demand, and returns it divided by 64 rounded up.
- Hardware readout/update paths refresh or clear the stored global state outside normal atomic flow.

## Dependencies
- Depends on DRM debug infrastructure and i915 display core/types.
- Uses global atomic object helpers from the i915 display core, pipe/plane/DBUF iteration macros, DDB slice helpers from `skl_watermark.h`, and CDCLK update logic through `intel_cdclk_update_dbuf_bw_min_cdclk()`.
- Uses allocation helpers `kzalloc_obj()`, `kmemdup()`, and `kfree()` for global state lifecycle.

## Integration Points
- Atomic check code calls `intel_dbuf_bw_calc_min_cdclk()` to decide whether DBUF bandwidth changes require CDCLK recalculation.
- CDCLK code consumes old/new DBUF-derived minimum CDCLK values and sets `need_cdclk_calc`.
- Modeset hardware-state setup calls `intel_dbuf_bw_update_hw_state()` to seed the global state from current CRTC states.
- Non-atomic CRTC disable paths call `intel_dbuf_bw_crtc_disable_noatomic()` to clear the disabled pipe's bandwidth accounting.
- `intel_dbuf_bw_init()` registers the global object under `display->dbuf_bw.obj`.

## Risks
- Cursor bandwidth is ignored by design; this assumes cursors remain too small to affect DBUF bandwidth guarantees.
- The model uses maximum data rate per slice times active plane count, reflecting equal-share arbiter behavior; inaccurate DDB slice masks or plane data rates can understate CDCLK needs.
- `intel_atomic_get_old_dbuf_bw_state()` and `intel_atomic_get_new_dbuf_bw_state()` assume the global object state exists once changes are detected.
- Pre-DISPLAY_VER 11 Y-plane accounting differs from newer platforms, so platform version conditions are important.
- Non-atomic disable state clearing must stay consistent with atomic state initialization to avoid stale bandwidth demands.

## Test and Build Signals
- Build signal is successful registration of the global state funcs and use of DBUF/CDCLK helper declarations.
- Atomic test scenarios should move/enable/disable non-cursor planes with different DDB slices and data rates and verify whether `need_cdclk_calc` changes when expected.
- Runtime validation can compare CDCLK decisions before and after plane composition changes on gen9+ platforms.
- Initialization/readout validation should confirm `intel_dbuf_bw_update_hw_state()` matches currently active CRTC watermark/DDB state and that non-atomic disable clears one pipe only.
