# Research: sources/linux/include/drm/drm_bridge_helper.h

## Purpose
This header declares a bridge helper for resetting the CRTC associated with a bridge pipeline. It provides a narrow helper surface for bridge-driven recovery or reconfiguration paths.

## Important APIs/data structures
- `drm_bridge_helper_reset_crtc(struct drm_bridge *bridge, struct drm_modeset_acquire_ctx *ctx)` resets the CRTC related to a bridge using a modeset acquire context.
- The header forward declares `struct drm_bridge` and `struct drm_modeset_acquire_ctx`.

## Control flow
Callers provide a bridge and modeset lock acquisition context. The helper implementation locates the relevant pipeline state and performs the CRTC reset operation under the appropriate modeset locking discipline.

## Dependencies
The declaration depends conceptually on bridge chain state, encoder/CRTC relationships, and DRM modeset locking. The implementation will need DRM bridge, CRTC, and atomic/helper internals.

## Integration points
Bridge drivers or bridge-related helper code can use this when a bridge event requires resetting the driving CRTC. It complements the larger bridge chain and atomic helper APIs without exposing another broad callback table.

## Risks
The helper must be called with a valid bridge that is attached into a pipeline. Incorrect acquire context handling can deadlock or fail with modeset lock backoff errors. Resetting the wrong CRTC would disrupt an unrelated display path.

## Test/build signals
Build coverage comes from any bridge helper users. Runtime signals include successful modeset lock acquisition, correct CRTC reset behavior, and no lockdep warnings in bridge-triggered reset paths.
