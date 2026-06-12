# Research: sources/linux/drivers/gpu/drm/tests/drm_atomic_test.c

## Purpose
This file provides a KUnit test for `drm_atomic_get_connector_for_encoder()`. It constructs a minimal atomic DRM device, enables a CRTC/connector pair, and verifies that the helper returns the connector attached to a given encoder.

## Important APIs/Data Structures
- `struct drm_atomic_test_priv` embeds a DRM device, primary plane, CRTC, encoder, and connector.
- `create_device()` builds the minimal DRM topology with `DRIVER_MODESET | DRIVER_ATOMIC`.
- `drm_test_drm_atomic_get_connector_for_encoder()` enables the connector on the CRTC and queries the current connector for the encoder.
- `drm_atomic_init_connector_funcs` supplies atomic connector reset/duplicate/destroy helpers.

## Control Flow
The test allocates a KUnit device and DRM device, creates a primary plane and CRTC, initializes a TMDS encoder, sets the encoder possible CRTC mask, initializes a virtual connector, attaches helper functions, connects the encoder, and resets mode config. It then obtains a CEA mode, enables the CRTC/connector with EDEADLK retry handling, drops locks, reacquires a modeset context, calls `drm_atomic_get_connector_for_encoder()`, and expects the returned pointer to match the test connector.

## Dependencies
The file depends on DRM atomic state, atomic UAPI, encoder, modeset helper vtables, DRM KUnit helpers, and KUnit assertions. It also relies on helper functions that create planes, CRTCs, display modes, and enabled atomic states.

## Integration Points
The registered suite `drm_test_atomic_get_connector_for_encoder` covers a shared atomic helper used by DRM drivers to discover connector state from encoder state. It is built through the DRM KUnit tests Makefile when DRM KUnit tests are enabled.

## Risks
The test covers one simple encoder-to-connector topology and does not exercise multiple connectors, disconnected encoders, or bridge chains. The helper is called after a committed state, so it verifies the common enabled path rather than all error paths. EDEADLK handling must finish and reinitialize acquire contexts correctly before the second query phase.

## Test/Build Signals
Build signals include successful compilation with DRM atomic and KUnit helper support. Runtime success is one passing KUnit case where the helper returns the connector attached to the encoder after an atomic enable commit.
