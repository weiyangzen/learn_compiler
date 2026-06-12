# Research: sources/linux/drivers/gpu/drm/tests/drm_framebuffer_test.c

## Purpose

This file tests DRM framebuffer validation and lifecycle helpers. It verifies internal framebuffer creation gatekeeping for size, pitch, handles, offsets, modifiers, flags, and multi-plane formats, plus source-coordinate bounds checks, framebuffer init/cleanup, lookup, and free behavior.

## Important APIs and Data Structures

- `struct drm_framebuffer_test` holds an expected `buffer_created` flag, a `struct drm_mode_fb_cmd2`, and a case name for parameterized framebuffer creation tests.
- `drm_framebuffer_create_cases` covers ABGR8888, NV12, YVU420, YUV420_10BIT, and X0L2 scenarios with valid and invalid dimensions, pitches, handles, offsets, flags, and modifiers.
- `struct drm_framebuffer_test_priv` embeds a mocked `struct drm_device` and boolean side-channel flags for mocked create/free callbacks.
- `fb_create_mock()` records whether validation reached the driver's `.fb_create` callback and returns `-EINVAL`.
- `mock_config_funcs` wires `.fb_create` into `dev->mode_config.funcs`.
- `struct drm_framebuffer_check_src_coords_case` parameterizes source-coordinate overflow checks.
- Tested APIs include `drm_internal_framebuffer_create()`, `drm_framebuffer_check_src_coords()`, `drm_framebuffer_init()`, `drm_framebuffer_cleanup()`, `drm_framebuffer_lookup()`, `drm_framebuffer_put()`, `drm_framebuffer_free()`, `drm_mode_object_add()`, and `drm_mode_object_find()`.

## Control Flow

The fixture allocates a KUnit parent device and DRM device, sets mode-config min/max dimensions, and installs the mock framebuffer create callback. Parameterized create tests call `drm_internal_framebuffer_create()` and assert whether validation reached `fb_create_mock()`. A separate modifiers-not-supported test enables `fb_modifiers_not_supported`, submits a modifier-bearing command, and expects `-EINVAL` without reaching the callback.

Source-coordinate tests construct synthetic framebuffer dimensions and 16.16 source rectangles to detect overflow. Lifecycle tests initialize framebuffers, inspect list and reference state, clean them up, look them up by ID, verify missing lookup returns NULL, reject NULL format and device mismatch, and ensure `drm_framebuffer_free()` unregisters the object and invokes `.destroy`.

## Dependencies

The file includes KUnit device/test support, DRM device, driver, mode, framebuffer, FourCC, KUnit helper, print headers, and the internal CRTC header. It depends on DRM mode-config object lists, IDR registration, framebuffer format info, and modifier validation rules.

## Integration Points

Framebuffer creation validation is a core boundary between userspace FB create requests and driver `.fb_create` callbacks. These tests verify that invalid requests are rejected before driver callbacks and valid requests pass validation. Lifecycle tests cover mode object registration, framebuffer list accounting, reference lookup, and destroy callback behavior used by DRM core and drivers.

## Risks

The parameter table is exact and policy-heavy: changes to accepted modifiers, unused-plane validation, pitch minima, or max dimension handling may require expectation updates. The mock `.fb_create` always returns an error after recording reachability, so these tests validate pre-driver gating rather than successful driver framebuffer allocation. Source-coordinate tests focus on overflow boundaries and not all clipping semantics.

## Test and Build Signals

The suite is named `drm_framebuffer` and is registered with `kunit_test_suite()`. Build signals include successful compile against DRM framebuffer, FourCC, mode object, and KUnit helper APIs. Runtime signals are parameterized create reachability, exact error return for unsupported modifiers, exact `drm_framebuffer_check_src_coords()` returns, correct list counts after cleanup, valid ID lookup, and destroy/unregistration behavior during free.
