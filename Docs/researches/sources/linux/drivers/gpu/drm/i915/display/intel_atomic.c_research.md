# Research: sources/linux/drivers/gpu/drm/i915/display/intel_atomic.c

## Purpose

`intel_atomic.c` implements i915 display atomic state helper functions for digital connector properties, connector/CRTC modeset detection, CRTC state duplication/destruction, Intel atomic state allocation/free/clear, and typed state retrieval.

## Important APIs and data structures

- Connector property hooks: `intel_digital_connector_atomic_get_property()`, `intel_digital_connector_atomic_set_property()`, and `intel_digital_connector_atomic_check()`.
- Connector state helpers: `intel_digital_connector_duplicate_state()`, `intel_connector_needs_modeset()`, and `intel_atomic_get_digital_connector_state()`.
- CRTC state helpers: `intel_crtc_duplicate_state()`, `intel_crtc_destroy_state()`, `intel_crtc_free_hw_state()`, and `intel_atomic_get_crtc_state()`.
- Atomic state lifecycle: `intel_atomic_state_alloc()`, `intel_atomic_state_free()`, and `intel_atomic_state_clear()`.
- State objects include `intel_digital_connector_state`, `intel_crtc_state`, `intel_atomic_state`, DRM connector/CRTC state, color property blobs, DP tunnel references, global state, and DSB pointers.

## Control flow

- Property get/set maps only `force_audio` and `broadcast_rgb` to Intel digital connector state; unknown properties return `-EINVAL` with atomic debug logging.
- `intel_digital_connector_atomic_check()` runs HDCP atomic checks and marks the attached CRTC mode-changed when fastset-relevant connector properties or HDR metadata differ.
- Connector/CRTC modeset helpers compare old/new connector CRTC assignment and call CRTC modeset predicates across the new atomic state.
- `intel_crtc_duplicate_state()` `kmemdup()`s the existing Intel CRTC state, duplicates DRM CRTC state, increments referenced color blobs and DP tunnel refs, then clears transient commit/update flags so the duplicate starts clean for a new atomic transaction.
- Destruction releases DRM CRTC helper state, color blobs, DP tunnel refs, DSB warnings, and memory.
- Intel atomic state allocation wraps `drm_atomic_state_init()`. Clear releases default DRM state, clears Intel global state, preserves the `internal` flag intentionally, resets modeset/DPLL booleans, and cleans inherited DP tunnel state.

## Dependencies

The file depends on DRM atomic, DRM atomic helper, DP tunnel support, fourcc definitions, DRM logging, and i915 modules for CDCLK, display types/core, DP tunnel, framebuffer, global state, HDCP, PSR, and SKL universal planes.

## Integration points

- DRM connector function tables use the digital connector property and duplicate-state hooks.
- Atomic check and commit paths rely on clean duplicated CRTC state flags for deciding pipe updates, watermarks, DSB use, async flips, FIFO changes, and other transient actions.
- HDCP, HDR metadata, privacy screen state, scaling, colorspace, content type, audio, and broadcast RGB changes integrate through connector atomic checks.
- DP tunnel references and inherited-state cleanup connect this file to DisplayPort tunneling lifecycle.
- Global state cleanup is delegated to `intel_atomic_clear_global_state()`.

## Risks

- Missing reference increments for blobs or tunnel refs during duplication would create use-after-free bugs; missing puts during destruction would leak.
- Forgetting to reset transient fields in duplicated CRTC state can cause stale update actions in unrelated commits.
- `state->internal` is deliberately preserved across clear; changing that behavior could break internal atomic transactions such as watermark sanitation.
- Connector property changes are forced to modeset through `mode_changed`; relaxing this could miss required hardware reprogramming.

## Test/build signals

- Build coverage should include DRM atomic, connector property, HDCP, DP tunnel, and global state paths.
- Runtime validation should exercise property get/set errors, duplicate/destroy under color-management blobs, DP tunnel ref lifecycle, HDR metadata changes, privacy/scaling changes, and repeated atomic-state clear/reuse.
- Debug signals include unknown property atomic logs and warnings if DSB state remains at CRTC destruction.
