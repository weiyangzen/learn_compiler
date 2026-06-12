# Research: sources/linux/drivers/gpu/drm/tests/drm_kunit_helpers.c

## Purpose
This file implements reusable DRM KUnit scaffolding for tests that need a mock device, DRM device, atomic state, primary plane, CRTC, enabled connector route, or auto-destroyed display mode. It reduces boilerplate across DRM helper tests by wrapping real DRM-managed and KUnit-managed lifetime APIs.

## Important APIs/data structures
- `drm_kunit_helper_alloc_device()` and `drm_kunit_helper_free_device()` register/unregister a fake KUnit-backed device named `drm-kunit-mock-device`.
- `__drm_kunit_helper_alloc_drm_device_with_driver()` allocates a container embedding a `drm_device`, assigns default atomic mode config functions, and runs `drmm_mode_config_init()`.
- `drm_kunit_helper_atomic_state_alloc()` allocates an atomic state, ties `drm_atomic_state_put()` to KUnit cleanup, and installs the caller's acquire context.
- `drm_kunit_helper_create_primary_plane()` and `drm_kunit_helper_create_crtc()` create mock KMS objects with default atomic state callbacks.
- `drm_kunit_helper_enable_crtc_connector()` creates and commits an atomic state enabling a CRTC/connector route with a supplied mode.
- `drm_kunit_add_mode_destroy_action()` and `drm_kunit_display_mode_from_cea_vic()` manage display-mode lifetime for tests.

## Control flow
Device setup starts with KUnit device registration, then DRM-managed allocation and mode-config initialization. Plane/CRTC helpers choose default callbacks and formats when callers pass `NULL`, allocate KMS objects, and attach helper callbacks. Atomic state helpers register cleanup actions immediately after allocation. The connector enable helper gets connector and CRTC states, assigns the CRTC, sets the mode, marks the CRTC enabled/active, and commits.

## Dependencies
The file depends on DRM atomic core, atomic helper, atomic UAPI, DRM driver setup, EDID/mode helpers, DRM-managed allocation, KUnit resources, KUnit device registration, and Linux platform/device APIs. It exports helper symbols with `EXPORT_SYMBOL_GPL()` for other DRM test objects.

## Integration points
Most DRM KUnit suites use these helpers to construct realistic KMS objects without hardware drivers. The helpers intentionally exercise the same DRM-managed lifetime, atomic state, and mode-config paths that production drivers use.

## Risks
`drm_kunit_helper_create_primary_plane()` accepts a `modifiers` argument but currently passes `default_plane_modifiers` to `__drmm_universal_plane_alloc()`, so callers expecting custom modifiers may not get them. The enable helper can return `-EDEADLK`; callers must retry the full atomic sequence. Tests that force early KUnit assertions inside helpers will abort rather than return ordinary errors.

## Test/build signals
This helper module is not a standalone test suite, but many DRM KUnit tests fail to build or initialize if its exported symbols or defaults change. Successful dependent tests signal that mock DRM device allocation, atomic state cleanup, plane/CRTC setup, and simple connector enabling still work.
