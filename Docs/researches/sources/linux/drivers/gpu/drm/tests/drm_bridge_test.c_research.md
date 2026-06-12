# Research: sources/linux/drivers/gpu/drm/tests/drm_bridge_test.c

## Purpose
This file contains KUnit tests for DRM bridge helpers, including current atomic bridge-state lookup, CRTC reset helper behavior for atomic and legacy bridges, and managed bridge allocation/reference lifetime.

## Important APIs/Data Structures
- `struct drm_bridge_priv` embeds a `drm_bridge` at a nonzero offset and tracks enable/disable calls plus private data.
- `struct drm_bridge_init_priv` owns the test DRM device, CRTC topology, bridge, connector, and destruction flag.
- `drm_test_bridge_legacy_funcs` and `drm_test_bridge_atomic_funcs` model legacy and atomic bridge callback sets.
- `drm_test_bridge_init()` creates a full DRM topology, allocates a managed bridge, attaches it to an encoder, creates a bridge connector, and resets mode config.
- Test suites cover `drm_bridge_get_current_state()`, `drm_bridge_helper_reset_crtc()`, and `devm_drm_bridge_alloc()` lifetime.

## Control Flow
Bridge initialization allocates a KUnit device and DRM device, creates primary plane and CRTC, initializes a TMDS encoder, allocates a managed bridge with selected callbacks, adds and attaches it, initializes a bridge connector, attaches the connector to the encoder, and resets DRM mode config.

The current-state tests commit an atomic bridge state and check that `drm_bridge_get_current_state()` returns the last committed state for atomic bridges, while legacy bridges return NULL. Reset-helper tests enable a CRTC/connector path, then call `drm_bridge_helper_reset_crtc()` and verify bridge disable/enable counters for atomic and legacy bridges; the disabled atomic case expects failure and no callback calls. Allocation tests create a managed bridge outside a full DRM device and verify destruction occurs on device unregister unless an extra bridge reference keeps it alive until `drm_bridge_put()`.

## Dependencies
The file depends on DRM bridge, bridge connector, bridge helper, atomic state helper, DRM KUnit helpers, KUnit device helpers, and KUnit assertions. Atomic bridge tests also depend on modeset acquire contexts and EDEADLK backoff handling.

## Integration Points
The tests exercise bridge helper behavior used by real DRM encoder/bridge chains. They are registered as three KUnit suites: `drm_test_bridge_get_current_state`, `drm_test_bridge_helper_reset_crtc`, and `drm_bridge_alloc`.

## Risks
The fake bridge callbacks only count invocations, so they validate sequencing but not hardware state transitions. The current-state test stores a bridge-state pointer from a committed state and expects it to remain current while protected by bridge locking. Managed allocation tests depend on KUnit device unregister ordering and bridge reference counts; changes in devres timing can affect expectations.

## Test/Build Signals
Build signals include DRM bridge connector/helper and KUnit device support. Runtime success means atomic bridge current-state lookup works, legacy lookup returns NULL, reset helper power-cycles enabled bridges and rejects disabled atomic bridges, and managed bridge lifetime respects extra references.
