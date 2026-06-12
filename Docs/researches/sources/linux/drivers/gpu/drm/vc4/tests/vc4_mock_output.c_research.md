# Research: sources/linux/drivers/gpu/drm/vc4/tests/vc4_mock_output.c

## Purpose
Creates dummy VC4 encoder/connector outputs and provides helpers to enable or disable outputs in DRM atomic states for KUnit tests.

## Important APIs/Data Structures
- `vc4_dummy_output()` allocates a `vc4_dummy_output`, initializes an encoder and connector, sets possible CRTC mask, and attaches them.
- `vc4_mock_atomic_add_output()` finds an encoder by VC4 type, binds connector to CRTC, sets a default 640x480 mode, and marks the CRTC active.
- `vc4_mock_atomic_del_output()` clears active mode and disconnects the connector from its CRTC in an atomic state.

## Control Flow
- Atomic helpers look up encoder and CRTC, acquire connector/CRTC state objects from the provided atomic state, and modify only the state needed by tests.

## Dependencies
- Depends on DRM atomic UAPI/state helpers, connector/encoder APIs, `vc4_find_encoder_by_type()`, mock header helpers, and KUnit.

## Integration Points
- Used by PV muxing tests to construct combinations of active outputs and run `drm_atomic_check_only()`.

## Risks
- The default mode is intentionally simple; tests focused on timing-sensitive behavior may need richer mode data.
- EDEADLK handling is left to callers, so test loops must back off correctly.

## Test/Build Signals
- Test signals include successful output creation and atomic state add/delete returning zero outside backoff cases.
