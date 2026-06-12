# Research: sources/linux/drivers/gpu/drm/drm_plane_helper.c

## Purpose

This file provides transitional helper functions for non-atomic primary plane support on top of the older CRTC `set_config` interface. It lets legacy drivers expose a primary plane while still programming the display through the CRTC configuration path.

## Important APIs/Data Structures

The exported helpers are `drm_plane_helper_update_primary()`, `drm_plane_helper_disable_primary()`, and `drm_plane_helper_destroy()`.

Local helpers include `get_connectors_for_crtc()`, which gathers connectors currently routed to a CRTC, and `drm_plane_helper_check_update()`, which builds temporary plane/CRTC state and reuses `drm_atomic_helper_check_plane_state()` for validation. Important structures are `struct drm_plane`, `struct drm_crtc`, `struct drm_framebuffer`, `struct drm_mode_set`, `struct drm_rect`, `struct drm_plane_state`, and `struct drm_crtc_state`.

## Control Flow

`drm_plane_helper_update_primary()` first rejects atomic modeset drivers, validates source and destination rectangles using `drm_plane_helper_check_update()` with no scaling and no positioning, and disables the plane if the validated state is not visible. For visible updates, it counts connectors currently attached to the CRTC, allocates a connector array, fills it, builds a `drm_mode_set` using the current CRTC mode and source offset, and calls the CRTC's `set_config()` callback directly. The connector array is freed before returning.

`get_connectors_for_crtc()` requires the device connection mutex to be locked, iterates connectors, and includes connectors whose current encoder points at the target CRTC. It supports the two-pass count/fill pattern used by the update helper.

`drm_plane_helper_disable_primary()` warns if used on an atomic driver and returns `-EINVAL`, preserving the legacy behavior that primary planes cannot normally be disabled independently. `drm_plane_helper_destroy()` calls `drm_plane_cleanup()` and frees the plane allocation.

## Dependencies

The file depends on DRM atomic helper validation, atomic UAPI state definitions, modeset locking, connector iteration, encoder/CRTC relationships, rectangle helpers, and plane helper public headers. It uses kernel allocation and export helpers.

## Integration Points

Legacy KMS drivers can install these helpers in their plane function tables for primary planes when they do not implement full plane programming. The update path integrates with the existing CRTC `set_config()` callback and current connector routing rather than directly programming plane hardware.

This file is not intended for new drivers. Its documentation explicitly recommends proper primary-plane and atomic support instead.

## Risks

The helpers assume legacy modeset locking and current connector state. `get_connectors_for_crtc()` warns if the connection mutex is not held, and `drm_plane_helper_update_primary()` uses `BUG_ON(num_connectors == 0)`, so invalid call context can crash the kernel.

The validation is intentionally restrictive: no scaling, no arbitrary positioning, and no updates to disabled CRTCs. Invisible updates call the plane's disable hook, which for primary planes often returns `-EINVAL`. Atomic drivers should not use these helpers except as historical compatibility.

Calling `set_config()` directly avoids extra cross-CRTC framebuffer refcounting because connectors are expected to remain on the same CRTC. If that assumption is violated by driver state, connector stealing or lifetime bugs can result.

## Test/Build Signals

Build signals include successful compilation with DRM atomic helpers even for legacy users. Runtime signals include valid primary updates through legacy setplane paths, connector gathering only under correct modeset locks, expected `-EINVAL` when disabling a primary plane, and clean plane cleanup through the destroy helper.
