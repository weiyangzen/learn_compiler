# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.c

## Purpose

This source implements DPU core performance accounting and voting. It computes per-CRTC bandwidth and core-clock requirements from plane state and display mode, checks those requirements against catalog limits, aggregates votes across enabled CRTCs, updates interconnect bandwidth, sets the DPU OPP clock rate, releases bandwidth after frame completion, and exposes debugfs tuning controls.

## Important APIs/Data Structures

- `enum dpu_perf_mode` defines normal, minimum, and fixed debug tuning modes.
- `dpu_core_perf_adjusted_mode_clk()` applies the catalog clock inefficiency factor.
- `_dpu_core_perf_calc_bw()` sums `dpu_plane_state::plane_fetch_bw` over planes and applies bandwidth inefficiency.
- `_dpu_core_perf_calc_clk()` uses adjusted mode timing and max plane clock.
- `dpu_core_perf_crtc_check()` fills `dpu_crtc_state::new_perf` and rejects excessive real-time bandwidth.
- `dpu_core_perf_crtc_update()` updates bus votes and OPP clock.
- `dpu_core_perf_crtc_release_bw()` drops bandwidth after pending frames drain.
- `dpu_core_perf_debugfs_init()` exposes perf knobs under `core_perf`.
- `dpu_core_perf_init()` stores catalog perf config and max clock.

## Control Flow

Atomic CRTC check calls `dpu_core_perf_crtc_check()`, which calculates new perf for the CRTC, aggregates enabled CRTC votes of the same client type, and compares against `max_bw_high`. Atomic flush calls `dpu_core_perf_crtc_update(crtc, 1)` before kickoff so bandwidth/clock are raised before hardware starts. Commit completion or disable calls update with `params_changed = 0`, allowing votes to drop. Frame-done processing calls `dpu_core_perf_crtc_release_bw()` when pending frames reach zero.

## Dependencies

The file depends on DRM atomic CRTC/plane iteration, `dpu_kms`, `dpu_crtc`, `dpu_plane_state`, catalog `dpu_perf_cfg`, interconnect `icc_set_bw()`, PM OPP `dev_pm_opp_set_rate()`, debugfs, tracepoints, and Linux arithmetic helpers such as `do_div()` and `DIV_ROUND_UP_ULL()`.

## Integration Points

CRTC atomic paths are the primary integration point. Plane atomic code must populate `plane_fetch_bw` and `plane_clk`. Catalog files provide perf limits and inefficiency factors. KMS provides interconnect paths, path count, bandwidth reference counting, device pointer, and max core clock.

## Risks

Bandwidth aggregation only considers enabled CRTCs matching `dpu_crtc_get_client_type()`, whose inline implementation currently treats any CRTC with state as real-time. Incorrect plane bandwidth/clock estimates propagate directly to under-voting or over-voting. The update order intentionally raises bandwidth before clock; changing it risks underruns. Debug fixed/minimum modes can hide perf bugs. `icc_set_bw()` return values are not checked in `_dpu_core_perf_crtc_update_bus()`.

## Test/Build Signals

Signals include atomic commit success under multi-plane load, rejection of bandwidth-heavy modes with `-E2BIG`, absence of underruns after perf votes, correct OPP rate changes, interconnect votes visible through platform tooling, frame-done bandwidth release traces, and debugfs entries under `core_perf` when `CONFIG_DEBUG_FS` is enabled.
