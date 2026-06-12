# Research: sources/linux/include/drm/drm_plane.h

## Purpose
`drm_plane.h` defines the core DRM plane abstraction: mutable plane state, driver callbacks, plane object storage, allocation/initialization APIs, format helpers, iteration macros, and common plane properties.

## Important APIs/Data Structures
Major types are `enum drm_scaling_filter`, `struct drm_plane_state`, `struct drm_plane_funcs`, `enum drm_plane_type`, and `struct drm_plane`. Public APIs include `drm_universal_plane_init()`, managed and unmanaged plane allocation macros, `drm_plane_cleanup()`, `drm_plane_index()`, `drm_plane_mask()`, `drm_plane_from_index()`, `drm_plane_force_disable()`, property setters, `drm_plane_find()`, plane iteration macros, format/modifier helpers, damage-clip helpers, scaling filter property creation, size hints, and color pipeline property creation.

## Control Flow
Drivers create a plane with supported CRTCs, formats, modifiers, a type, and callback table. Userspace requests update plane state through legacy or atomic paths. Atomic paths duplicate state, set properties, validate in later atomic checks, then commit. Helper inlines derive source and destination rectangles from raw state fields; drivers are expected to rely on clipped `src` and `dst` after atomic helper checks.

## Dependencies
The header depends on lists, ctype, panic dump support, mode objects, color management, rectangles, modeset locks, and utility macros. It references CRTCs, framebuffers, properties, atomic state, DMA fences, and helper function tables.

## Integration Points
Planes integrate with CRTC scanout, framebuffer lifetime, KMS properties, atomic commits, damage tracking, panic notifiers, color operations, leasing/object lookup, and legacy IOCTL compatibility. Primary and cursor plane pointers are also tied to CRTC setup.

## Risks
The header documents several traps: drivers must not write core state fields directly, private atomic property setters must not validate incomplete state or touch persistent data, and subclassed state must correctly refcount resources. UABI values in `enum drm_plane_type` must remain stable. Format/modifier validation impacts userspace-visible capability masks.

## Test/Build Signals
Useful coverage includes atomic and legacy plane updates, format/modifier filtering, damage clip blob parsing, state duplication/destruction, property creation, plane iteration masks, panic notifier registration, and compile coverage for managed allocation macros.
