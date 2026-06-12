# Research: sources/linux/drivers/gpu/drm/i915/display/intel_bw.h

## Purpose
`intel_bw.h` exposes the bandwidth/SAGV global-state interface used by the i915 display modeset and commit paths. It keeps `struct intel_bw_state` opaque while allowing atomic code, PM Demand code, and CRTC disable paths to obtain and act on bandwidth state.

## Important APIs and Data Structures
- Forward declarations cover `intel_atomic_state`, `intel_bw_state`, `intel_crtc`, `intel_crtc_state`, `intel_display`, and `intel_global_state`.
- `to_intel_bw_state()` converts from a generic global state to the bandwidth state.
- `intel_atomic_get_old_bw_state()`, `intel_atomic_get_new_bw_state()`, and `intel_atomic_get_bw_state()` expose read/write accessors for atomic transactions.
- Lifecycle and check APIs are `intel_bw_init_hw()`, `intel_bw_init()`, `intel_bw_atomic_check()`, `intel_bw_update_hw_state()`, and `intel_bw_crtc_disable_noatomic()`.
- Commit/PM Demand helpers include `intel_bw_pmdemand_needs_update()`, `intel_bw_can_enable_sagv()`, `icl_sagv_pre_plane_update()`, `icl_sagv_post_plane_update()`, and `intel_bw_qgv_point_peakbw()`.

## Control Flow
Callers initialize the object with `intel_bw_init()`, populate hardware-derived bandwidth limits with `intel_bw_init_hw()`, and then invoke `intel_bw_atomic_check()` during atomic validation. Commit code uses the pre/post SAGV helpers around plane updates. State recovery paths call `intel_bw_update_hw_state()` or `intel_bw_crtc_disable_noatomic()` when reconstructing or adjusting state outside a full atomic commit.

## Dependencies
The header depends directly on `<drm/drm_atomic.h>` and on i915 display type declarations supplied elsewhere. It intentionally hides the internals of `struct intel_bw_state`, forcing callers to use the exported helpers.

## Integration Points
This header is consumed by display atomic check, modeset commit, PM Demand, and CRTC state management code. `intel_bw_qgv_point_peakbw()` is the bridge for MTL+ PM Demand QGV bandwidth programming, while `intel_bw_can_enable_sagv()` lets other code test whether aggregate display state permits SAGV.

## Risks
Because the state type is opaque, callers cannot validate fields directly; API misuse is mainly around calling old/new/get helpers in the wrong atomic phase or assuming SAGV semantics are the same across display versions. The `icl_`-prefixed pre/post update names also cover display versions 11-13 behavior specifically, while newer PM Demand paths use different exported signals.

## Test and Build Signals
Header build failures indicate missing declarations, signature drift, or include-order regressions. Runtime validation is indirect through atomic bandwidth checks, SAGV transitions, and PM Demand update detection.
