# Research: sources/linux/drivers/gpu/drm/drm_self_refresh_helper.c

## Purpose

This file implements helper logic for atomic drivers that support panel self refresh. It schedules automatic self-refresh entry after activity, updates average entry/exit timing, and alters atomic state to make self-refresh exit transparent to userspace.

## Important APIs/Data Structures

`struct drm_self_refresh_data` stores the target CRTC, delayed entry work, a mutex, and EWMA timing data for self-refresh entry and exit. `SELF_REFRESH_AVG_SEED_MS` seeds both averages at 200 ms. Exported APIs are `drm_self_refresh_helper_update_avg_times()`, `drm_self_refresh_helper_alter_state()`, `drm_self_refresh_helper_init()`, and `drm_self_refresh_helper_cleanup()`.

## Control Flow

The delayed entry worker allocates an atomic state, gets the CRTC state, ignores disabled CRTCs, adds affected connectors, requires every connector state to be self-refresh aware, marks the CRTC inactive with `self_refresh_active = true`, and commits. `-EDEADLK` is handled through atomic state clear and modeset backoff.

`drm_self_refresh_helper_alter_state()` runs during atomic check. If an update would otherwise be async or disallow modeset while leaving self refresh, it flips the state back to a modeset-capable synchronous update. For active CRTCs with self-refresh data, it computes a delay from the entry and exit EWMAs and schedules entry work.

## Dependencies

The helper depends on DRM atomic state, modeset locking, connector and CRTC state fields for self refresh, workqueues, EWMA helpers, and atomic commit paths that call the update and alter hooks at the documented points.

## Integration Points

Drivers initialize the helper per CRTC with `drm_self_refresh_helper_init()` and clean it up on unload. Atomic check paths call `drm_self_refresh_helper_alter_state()`, and commit-tail timing code calls `drm_self_refresh_helper_update_avg_times()` after hardware application.

## Risks

Self refresh is hidden from userspace by mutating atomic state, so driver atomic checks must correctly reject unsupported self-refresh transitions. Entry work races with new activity through normal atomic state locking and commit checks. Cleanup must cancel delayed work after clearing `crtc->self_refresh_data`.

## Test/Build Signals

Runtime tests should verify no entry when connectors are not self-refresh aware, entry after inactivity, exit on any affected-pipe update, correct handling of disabled CRTCs, EWMA update on transitions, and no delayed work after cleanup.
