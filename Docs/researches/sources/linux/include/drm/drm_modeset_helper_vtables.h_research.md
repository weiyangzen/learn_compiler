# Research: sources/linux/include/drm/drm_modeset_helper_vtables.h

## Purpose
`drm_modeset_helper_vtables.h` declares helper callback tables for CRTC, encoder, connector, plane, and global mode-config helper behavior. These vtables are consumed by legacy and atomic modeset helpers to validate modes, compute state, prepare framebuffers, sequence hardware enable/disable, handle writeback, and manage HPD.

## Important APIs/Data Structures
- `struct drm_crtc_helper_funcs` covers legacy DPMS/prepare/commit/mode_set paths, atomic mode validation/check, begin/flush, enable/disable, scanout position, and vblank timeout handling.
- `struct drm_encoder_helper_funcs` covers mode validation/fixup, mode setting, atomic mode setting, detect, enable/disable, and atomic check.
- `struct drm_connector_helper_funcs` covers mode enumeration, atomic-aware detection and mode validation, encoder selection, connector atomic check/commit, writeback job prepare/cleanup, and HPD enable/disable.
- `struct drm_plane_helper_funcs` covers framebuffer preparation/cleanup, optional access begin/end, atomic plane check/update/enable/disable, async checks/updates, and format-modifier support checks.
- `struct drm_mode_config_helper_funcs` provides global helper callbacks such as atomic commit tail.
- Inline `*_helper_add()` functions store helper-private vtable pointers in the corresponding KMS objects.

## Control Flow
During connector probing, helper code calls connector detection, get-modes, and mode-valid callbacks. During atomic check, helpers call connector/encoder/CRTC/plane validation hooks in documented phases and may call some hooks multiple times. During commit, helpers prepare framebuffers, enable/disable CRTCs and encoders in the required order, update planes, flush CRTCs, complete writeback jobs, and clean up resources. Legacy helpers call deprecated DPMS/prepare/commit/mode-set hooks.

## Dependencies
The header includes `drm_crtc.h` and `drm_encoder.h` and forward-declares scanout buffer/writeback types. It references many DRM atomic, connector, CRTC, plane, framebuffer, and mode structures.

## Integration Points
These vtables are a major integration surface between driver hardware code and DRM helper libraries. They plug into probe helpers, atomic helpers, legacy CRTC helpers, writeback connectors, HPD polling, vblank timestamping, GEM plane helpers, and runtime PM sequencing.

## Risks
Several callbacks are deprecated for atomic drivers but still supported for transition paths. Check-phase callbacks must not touch persistent hardware or software state outside the atomic state. Mode constraints must be placed at the right level: connector `mode_valid` filters probed sink modes only, while CRTC/encoder/bridge validation enforces source hardware limits. `prepare_fb()` must not block on rendering for async commits. Enable/disable callbacks must be true inverses for runtime PM and ACTIVE-property behavior.

## Test/Build Signals
Build requires broad KMS helper support and object definitions. Tests should cover callback sequencing for atomic enable/disable, repeated atomic checks, connector detect/get-modes locking, framebuffer prepare/cleanup pairing, async update paths, writeback job lifecycle, HPD enable/disable balance, and fallback behavior when optional hooks are absent.
