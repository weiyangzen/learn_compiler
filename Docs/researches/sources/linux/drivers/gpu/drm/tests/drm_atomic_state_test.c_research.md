# Research: sources/linux/drivers/gpu/drm/tests/drm_atomic_state_test.c

## Purpose
This file contains KUnit tests for DRM atomic state helpers related to modeset validation and clone-mode handling. It builds small in-memory DRM devices with planes, CRTCs, encoders, and connectors, then verifies helper behavior without real hardware.

## Important APIs/Data Structures
- `struct drm_atomic_test_priv` embeds a test DRM device plus one plane, one CRTC, three encoders, and two connectors.
- `struct drm_clone_mode_test` parameterizes clone-mode tests with encoder masks and expected results.
- `drm_atomic_test_init_drm_components()` creates the test device and optionally initializes connectors attached to encoders.
- `set_up_atomic_state()` prepares and optionally commits an atomic state with an enabled CRTC and connector mask.
- `drm_test_check_connector_changed_modeset()` verifies connector changes trigger encoder `atomic_mode_set()`.
- `drm_test_check_in_clone_mode()` and `drm_test_check_valid_clones()` test `drm_crtc_in_clone_mode()` and `drm_atomic_helper_check_modeset()` clone validation.

## Control Flow
Each test allocates a DRM test device through DRM KUnit helpers, creates a primary plane and CRTC, initializes three encoders with possible clone masks, and optionally attaches two connectors with fixed modes. The connector-change test commits an initial connector, builds a second atomic state that swaps connectors on the same CRTC, commits it, and checks that the mode-set callback count increased.

Clone-mode tests are parameterized. One path constructs only a `drm_crtc_state` and checks whether an encoder mask is recognized as clone mode. The validation path constructs a DRM device without connectors, sets up an enabled CRTC state with a dummy connector mask, injects encoder masks, forces a modeset, and checks whether `drm_atomic_helper_check_modeset()` returns success or `-EINVAL`. EDEADLK retries use DRM modeset backoff.

## Dependencies
The file depends on DRM atomic, atomic helper, atomic UAPI, KUnit helper, and probe helper APIs. It relies on KUnit parameter generation, KUnit assertions, and DRM managed object cleanup supplied by the helper library.

## Integration Points
The tests validate behavior in shared DRM atomic helper code, so regressions here indicate changes affecting many DRM drivers. The file is included in the DRM KUnit test object list and registers two suites: `drm_validate_clone_mode` and `drm_validate_modeset`.

## Risks
`modeset_counter` is global, so tests assume KUnit suite execution does not race these cases in a way that invalidates relative counter comparisons. The test topology is simplified and manually sets `connector_mask` in the no-connector path, so it targets helper logic rather than full connector routing. EDEADLK retry loops must clear state correctly to avoid stale locks or state across retries.

## Test/Build Signals
Build signals include compilation with DRM atomic helpers and DRM KUnit helpers enabled. Runtime success means connector swaps invoke a modeset, single-encoder masks are not clone mode, compatible clone masks pass, and incompatible clone masks fail with `-EINVAL`.
