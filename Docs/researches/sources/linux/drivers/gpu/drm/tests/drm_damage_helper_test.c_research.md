# Research: sources/linux/drivers/gpu/drm/tests/drm_damage_helper_test.c

## Purpose

This file tests DRM atomic damage iteration behavior for plane framebuffer damage clips. It verifies how `drm_atomic_helper_damage_iter_init()` and `drm_atomic_for_each_plane_damage()` handle missing damage, explicit damage rectangles, fractional source coordinates, moved source rectangles, clipped intersections, invisible planes, NULL CRTC, and NULL framebuffer cases.

## Important APIs and Data Structures

- `struct drm_damage_mock` contains the minimum mocked DRM device, driver, plane, framebuffer, property, current plane state, and old plane state needed for damage clip tests.
- `drm_damage_helper_init()` seeds a 2048x2048 framebuffer, visible plane state, non-NULL CRTC sentinel, damage-clip property plumbing, and calls `drm_plane_enable_fb_damage_clips()`.
- `set_plane_src()` writes both legacy fixed-point source fields and the embedded `struct drm_rect src`.
- `set_damage_clip()`, `set_damage_blob()`, and `set_plane_damage()` build in-memory property blobs pointing at `struct drm_mode_rect` damage arrays.
- `check_damage_clip()` validates expected integer damage bounds and also checks that returned damage stays inside the rounded source rectangle.
- The tested APIs are `drm_atomic_helper_damage_iter_init()` and the `drm_atomic_for_each_plane_damage()` iteration macro.

## Control Flow

Each test starts from the common mock fixture, configures `old_state` and `state`, optionally attaches a damage blob to the new state, initializes a damage iterator, and counts or validates returned clips. No-damage tests expect a full-plane damage rectangle when the plane is visible and attached, unless the plane is invisible, has no CRTC, or has no framebuffer. Single-damage tests validate passthrough, clipping to source bounds, dropping fully outside damage, and fallback to full source damage when the source moved. Multi-damage tests validate iteration order for two clips, clipping of intersecting clips, skipping outside clips, full-source fallback on source movement, and zero results when not visible.

## Dependencies

The file depends on KUnit, `drm_damage_helper.h`, `drm_framebuffer.h`, `drm_plane.h`, and `drm_drv.h`. It constructs only enough device and property state for `drm_plane_enable_fb_damage_clips()` and damage iteration to work; it does not allocate a full DRM KUnit device.

## Integration Points

The tested damage iterator is an integration point between atomic plane state updates, framebuffer damage clip properties, and helpers used by drivers to limit screen updates. The fixture models how userspace-provided damage blobs are stored in `state.fb_damage_clips` and how driver code consumes normalized `struct drm_rect` clips during atomic commits.

## Risks

Rounding is a central risk: source rectangles are 16.16 fixed point, while damage clips are integer pixel rectangles, so regressions can miss edge pixels or overrun source bounds. Source movement must invalidate explicit damage and force full-source damage. The mock uses stack-backed property blobs and a `ZERO_SIZE_PTR` CRTC sentinel, so it validates helper logic but not lifetime or real modeset object behavior. There is also a duplicated `if (num_hits == 1)` line in one multi-damage test, which is harmless for behavior but notable for readability.

## Test and Build Signals

The suite is named `drm_damage_helper` and is registered with `kunit_test_suite()`. Build success requires the DRM damage, plane, framebuffer, and driver headers. Runtime KUnit signals are exact clip counts and exact rounded/clipped rectangle coordinates across 21 damage-iteration cases.
