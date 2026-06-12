# Research: sources/linux/drivers/gpu/drm/i915/display/skl_watermark.c

## Purpose

This file implements Skylake-and-newer display watermarks, DDB allocation, DBUF slice state, SAGV coordination, IPC control, MBUS joining, package C latency programming, hardware state readout, sanitization, and debugfs reporting. It computes per-plane watermark levels from plane geometry, format, tiling, pixel rate, latency tables, and DBUF availability, then forces plane updates when register-visible watermarks or DDB allocations change.

## Important APIs/Data Structures

- Public APIs from `skl_watermark.h` implemented here include SAGV pre/post hooks, CRTC SAGV capability checks, DBUF state access/init/update helpers, watermark IPC init/update/status, DDB overlap helpers, watermark state verification, noatomic disable helpers, prefill line helpers, `skl_wm_init()`, and `skl_watermark_max_latency()`.
- `struct intel_dbuf_state` is the global atomic state for DBUF: per-pipe `ddb`, per-pipe `weight`, per-pipe `slices`, `enabled_slices`, `active_pipes`, `mdclk_cdclk_ratio`, and `joined_mbus`.
- `struct skl_wm_params` is the per-plane calculation input: tiling/compression flags, width, cpp, pixel rate, scanline minima, bytes per line, blocks per line, tile minimum, line time, and DBUF block size.
- `struct dbuf_slice_conf_entry` tables encode allowed pipe-to-DBUF slice layouts for ICL, TGL, DG2, and ADL-P-style platforms, including whether MBUS is joined.
- `struct skl_plane_ddb_iter` tracks remaining DDB allocation capacity and relative data-rate budget while assigning plane DDB ranges.

## Control Flow

Initialization starts in `skl_wm_init()`: it initializes SAGV state, reads and adjusts watermark latency tables, and installs `skl_wm_funcs` into `display->funcs.wm`. `intel_dbuf_init()` separately allocates the global DBUF object and seeds enabled slice state from hardware.

Atomic watermark computation enters `skl_compute_wm()` through the display watermark function table. It first calls `skl_build_pipe_wm()` for each changed CRTC. That function iterates new plane states on the pipe, builds raw plane watermarks using either `skl_build_plane_wm()` or `icl_build_plane_wm()`, copies raw to optimal, and calls `skl_wm_check_vblank()` to disable levels that cannot prefill within vblank or SAGV block time.

Per-plane computation starts with `skl_compute_plane_wm_params()`, which derives `skl_wm_params` from framebuffer format/modifier, source width, rotation, pixel rate, and color plane. `skl_compute_wm_levels()` walks all latency levels and calls `skl_compute_plane_wm()`. That routine evaluates method1/method2 equations, applies Y-tile minimums, line/block limits, Gen9 workarounds, monotonicity, min-DDB allocation, line enable semantics, and SAGV capability. Transition WMs are computed by `skl_compute_transition_wm()`, and TGL+ SAGV WMs by `tgl_compute_sagv_wm()`.

After raw watermarks are available, `skl_compute_ddb()` computes DBUF and DDB state. It gets the global DBUF state, updates active pipes, locks/serializes global state as needed, determines MBUS joining, selects per-pipe DBUF slice masks with platform tables, computes enabled slices, updates per-pipe weights, allocates CRTC DDB ranges, then calls `skl_crtc_allocate_plane_ddb()` for each changed CRTC. Plane DDB allocation reserves cursor blocks, finds the highest watermark level that fits, assigns required and extra blocks proportionally to relative data rates, handles pre-ICL NV12 split Y/UV DDB, writes Xe3+ min/interim DDB values, and disables watermarks that no longer fit.

Final atomic integration in `skl_compute_wm()` determines whether software SAGV watermarks should be selected, calls `skl_wm_add_affected_planes()` so changed watermark registers force plane updates, and prints debug change logs. `skl_ddb_add_affected_planes()` similarly forces plane updates for changed DDB allocations and rejects async flips that would need watermark/DDB changes.

SAGV control is split by generation. `intel_sagv_pre_plane_update()` disables SAGV before a plane update when the new bandwidth state cannot support it; `intel_sagv_post_plane_update()` enables it after the plane update when safe. `intel_crtc_can_enable_sagv()` rejects inherited states, disabled module parameters, unsuitable Gen9/Gen11 watermark levels, and TGL+ states without SAGV WM0.

DBUF/MBUS update hooks power up new slices before plane updates, power down unused slices after plane updates, update MBUS join state in the correct pre/post direction, program pipe MBUS DBOX credits, and update MDCLK/CDCLK tracker ratios. Sanitization disables redundant MBUS joining and turns off planes when BIOS DBUF allocation is inconsistent or overlapping.

Hardware readout and verification use `skl_wm_get_hw_state()`, `skl_pipe_wm_get_hw_state()`, `skl_pipe_ddb_get_hw_state()`, and `intel_wm_state_verify()` to compare MMIO-visible watermark/DDB state against computed software state.

## Dependencies

The file depends on i915 atomic state, bandwidth, CDCLK, CRTC, power, RPM, display register access, display workarounds, DRAM info, framebuffer helpers, fixed-point arithmetic, flip queue timing, plane helpers, vblank waits, generic watermark helpers, prefill/scaler helpers, universal plane registers, and watermark registers. It also uses DRM debugfs/seq-file infrastructure and PCode registers for memory latency and SAGV control.

## Integration Points

- `display->funcs.wm` receives `skl_wm_funcs`, making `skl_compute_wm()`, `skl_wm_get_hw_state()`, and `skl_wm_sanitize()` part of the display atomic commit pipeline.
- Plane programming in `skl_universal_plane.c` consumes `crtc_state->wm.skl.optimal`, plane DDB entries, and Xe3 min/interim DDB fields when writing `PLANE_WM*` and `PLANE_BUF_CFG`.
- Bandwidth state (`intel_bw_state`) decides SAGV eligibility; CDCLK state is updated when MBUS joining changes.
- DBUF global atomic state participates in serialization and locking with other global objects.
- Debugfs exposes `i915_ipc_status` and `i915_sagv_status`.
- Package C latency programming integrates with flip queue timing, VRR state, and watermark latency tables.

## Risks

- Watermark equations are sensitive to latency table quality, tiling, compression, rotation, DBUF block size, and line-time calculations; underestimation risks underruns.
- DDB allocation must avoid overlaps across pipes and planes. The code includes sanitization for BIOS misprogramming because invalid overlaps can hang hardware.
- Async flips cannot modify DDB or watermark registers. Any hidden allocation change forces async flip cancellation or returns `-EINVAL`.
- SAGV and MBUS updates require strict ordering around plane updates to avoid memory access stalls or underruns.
- Platform tables for DBUF slices/MBUS joining are declarative and easy to stale when new pipe combinations or platforms appear.
- `skl_wm_plane_disable_noatomic()` initializes `plane_ddb` twice and does not separately clear `plane_ddb_y`, which may be intentional only if ignored on affected paths or may deserve review in future work.

## Test/Build Signals

- Build should cover `CONFIG_DRM_I915` with debugfs, PCode, and the relevant display platform paths.
- Runtime signals include KMS debug output from watermark/DDB changes, DBUF slice mismatch errors, watermark mismatch errors, underrun reports, SAGV debugfs status, IPC debugfs toggling, and failure to perform async flip when watermarks change.
- Focused test scenarios include multi-pipe DBUF slice transitions, MBUS join/unjoin, NV12 and CCS planes, cursor offscreen disable, VRR prefill guardband, SAGV enable/disable transitions, display version 9/11/12/14/20/30/35 behavior, and BIOS misconfigured DBUF recovery.
- No build or test command was run for this documentation-only research item.
