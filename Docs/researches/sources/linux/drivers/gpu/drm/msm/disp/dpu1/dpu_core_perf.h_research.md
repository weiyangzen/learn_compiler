# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.h

## Purpose

This header defines the DPU core performance interface shared between CRTC/KMS code and `dpu_core_perf.c`. It declares the state structures used to track bandwidth and clock votes, plus the public functions for perf calculation, update, bandwidth release, initialization, and debugfs setup.

## Important APIs/Data Structures

- `struct dpu_core_perf_params` holds `max_per_pipe_ib`, aggregate `bw_ctl`, and `core_clk_rate`.
- `struct dpu_core_perf_tune` stores the debug performance mode.
- `struct dpu_core_perf` stores the platform `dpu_perf_cfg`, current/max core clock, debug tuning state, bandwidth-release flag, and fixed debug vote values.
- `dpu_core_perf_adjusted_mode_clk()` applies catalog clock inefficiency.
- `dpu_core_perf_crtc_check()` validates and stores new perf on a CRTC state.
- `dpu_core_perf_crtc_update()` commits perf votes.
- `dpu_core_perf_crtc_release_bw()` releases bandwidth after frames complete.
- `dpu_core_perf_init()` initializes the perf context.
- `dpu_core_perf_debugfs_init()` creates debugfs controls.

## Control Flow

The header has no direct control flow. Its declarations support the atomic lifecycle: check computes `new_perf`, flush raises votes, completion/disable lowers votes, and frame-done paths release bandwidth when allowed.

## Dependencies

It includes Linux type, dcache, and mutex headers, DRM CRTC definitions, and `dpu_hw_catalog.h` for `struct dpu_perf_cfg`. It forward-declares `struct dpu_kms` for debugfs initialization.

## Integration Points

`struct dpu_core_perf_params` is embedded in both `struct dpu_crtc` as `cur_perf` and `struct dpu_crtc_state` as `new_perf`. `struct dpu_core_perf` is held by `struct dpu_kms`. Catalog files provide the `dpu_perf_cfg` values passed to `dpu_core_perf_init()`.

## Risks

The structures are part of cross-file state coordination; changing fields or semantics requires updating CRTC, KMS, and debugfs users. The debug fixed vote fields are in mixed units documented as Hz and KBps, while internal bandwidth calculations convert between Bps and KBps, so unit mistakes are easy. The header exposes no locking rules; callers must respect the atomic and commit sequencing implemented in the C file.

## Test/Build Signals

Build signals include successful compilation of `dpu_crtc.c`, `dpu_core_perf.c`, and KMS users. Runtime signals include populated `new_perf` and `cur_perf`, debugfs `core_perf` files, successful bandwidth release after frame done, and clock-rate changes bounded by `max_core_clk_rate`.
