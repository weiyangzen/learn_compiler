# Research: sources/linux/include/drm/drm_crtc_helper.h

## Purpose
`drm_crtc_helper.h` declares legacy modesetting helper entry points shared by DRM drivers. It provides common control paths for CRTC configuration, mode setting, DPMS, suspend/resume restoration, and forced disable.

## Important APIs/Data Structures
The file is declaration-only. Key APIs are `drm_helper_disable_unused_functions()`, `drm_crtc_helper_set_config()`, `drm_crtc_helper_set_mode()`, `drm_crtc_helper_atomic_check()`, `drm_helper_crtc_in_use()`, `drm_helper_encoder_in_use()`, `drm_helper_connector_dpms()`, `drm_helper_resume_force_mode()`, and `drm_helper_force_disable_all()`.

## Control Flow
Legacy SETCRTC-style configuration can delegate to `drm_crtc_helper_set_config()`, which coordinates a `drm_mode_set` with modeset acquire context. `drm_crtc_helper_set_mode()` applies a display mode to a CRTC with an old framebuffer reference. Driver suspend/resume paths can call resume or force-disable helpers to restore or shut down display pipelines.

## Dependencies
It includes only `linux/types.h` and forward-declares DRM atomic state, connector, CRTC, device, display mode, encoder, framebuffer, mode set, and acquire context structures.

## Integration Points
This header plugs legacy helpers into `drm_crtc_funcs.set_config` and into connector DPMS paths. It also bridges older helper-based modesetting with atomic validation through `drm_crtc_helper_atomic_check()`.

## Risks
These helpers are compatibility-oriented and may not model all atomic-only driver constraints. Mixing them with driver-private state requires careful locking and mode_config consistency. Force-disabling all outputs during error or suspend paths can expose missing cleanup in drivers.

## Test/Build Signals
Build signals are mainly prototype and include-order correctness. Runtime signals include legacy modeset IOCTL tests, DPMS behavior, suspend/resume display restoration, and unused-pipeline disable behavior.
