# Research: sources/linux/drivers/gpu/drm/drm_bridge_helper.c

## Purpose

This file provides a small bridge helper for resetting the active CRTC pipeline that feeds a given DRM bridge. It is used when a bridge driver needs to power-cycle or reset the upstream pipeline through the generic atomic helper path.

## Important APIs/Data Structures

- The exported API is `drm_bridge_helper_reset_crtc(struct drm_bridge *bridge, struct drm_modeset_acquire_ctx *ctx)`.
- It uses `bridge->encoder` to find the encoder and device, then discovers the connector attached to that encoder with `drm_atomic_get_connector_for_encoder()`.
- It relies on `connector->state->crtc` to identify the CRTC to reset.
- The caller supplies a `struct drm_modeset_acquire_ctx` so `-EDEADLK` can be handled by the surrounding atomic sequence.

## Control Flow

- The helper locks `dev->mode_config.connection_mutex` with the supplied acquire context.
- It asks the atomic core for the connector currently associated with the encoder.
- It rejects missing connector state with `-EINVAL`.
- It calls `drm_atomic_helper_reset_crtc()` on the connector state's CRTC.
- It always releases `connection_mutex` before returning the reset result.

## Dependencies

- DRM bridge, atomic, atomic-helper, and modeset-lock APIs.
- A valid `bridge->encoder` association from prior bridge attachment.
- Connector state must already be initialized and point to the CRTC being reset.

## Integration Points

- Bridge drivers can call this helper from operations that need to reset the display path feeding the bridge.
- The helper integrates with the modeset lock acquisition framework rather than owning a standalone retry loop.
- It delegates the actual reset semantics to `drm_atomic_helper_reset_crtc()`, so its behavior tracks that helper's limitations.

## Risks

- A bridge without an attached encoder will dereference invalid state; callers must only use it after successful attachment.
- `-EDEADLK` is not handled locally. The caller must restart the whole atomic operation when lock backoff is required.
- If the connector has no state, the helper returns `-EINVAL`; callers should not assume every attached encoder has a resettable active connector.

## Test/Build Signals

- Build signal is successful linkage of the exported `drm_bridge_helper_reset_crtc()` symbol.
- Runtime validation should confirm the helper returns `0` for an attached bridge with a valid connector/CRTC state and propagates lock-acquisition errors.
- Atomic retry tests should verify that `-EDEADLK` from locking or reset is visible to the caller.
