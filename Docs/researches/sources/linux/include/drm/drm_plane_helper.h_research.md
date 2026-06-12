# Research: sources/linux/include/drm/drm_plane_helper.h

## Purpose
`drm_plane_helper.h` declares legacy/non-atomic primary plane helper callbacks and a macro for wiring them into a `drm_plane_funcs` table.

## Important APIs/Data Structures
The declared helpers are `drm_plane_helper_update_primary()`, `drm_plane_helper_disable_primary()`, and `drm_plane_helper_destroy()`. `DRM_PLANE_NON_ATOMIC_FUNCS` expands to default `.update_plane`, `.disable_plane`, and `.destroy` assignments.

## Control Flow
Non-atomic drivers can use the macro so legacy plane IOCTLs call the helper update/disable paths and unload calls the helper destroy path. The header itself only provides declarations and the callback initializer macro.

## Dependencies
It depends on Linux fixed-width types and forward declarations for CRTC, framebuffer, modeset acquire context, and plane objects.

## Integration Points
The helper functions integrate with `struct drm_plane_funcs` from `drm_plane.h` and the legacy modeset plane interfaces. The comments explicitly mark non-atomic interfaces as deprecated for new drivers.

## Risks
Using these helpers in new atomic drivers is a design risk because the non-atomic interface is deprecated. Drivers must ensure the helper behavior matches primary-plane hardware limitations and object lifetime expectations.

## Test/Build Signals
Compile tests should verify the macro expands cleanly inside a `drm_plane_funcs` initializer. Runtime signals come from legacy SETPLANE disable/update paths and driver unload cleanup in non-atomic drivers.
