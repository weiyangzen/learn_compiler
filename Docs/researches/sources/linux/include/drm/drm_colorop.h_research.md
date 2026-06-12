# Research: sources/linux/include/drm/drm_colorop.h

## Purpose
This header defines DRM color operation objects used to describe per-plane color pipelines. A colorop represents one operation, such as a 1D curve, 1D LUT, CTM, multiplier, or 3D LUT, and colorops are chained through a read-only next pointer to form a pipeline controlled by atomic state.

## Important APIs/data structures
- `DRM_COLOROP_FLAG_ALLOW_BYPASS` enables an optional bypass property.
- `enum drm_colorop_curve_1d_type` defines built-in transfer functions such as sRGB, PQ, BT.2020, and gamma 2.2 variants.
- `struct drm_colorop_state` stores mutable atomic values: bypass, curve type, multiplier, data blob, backpointer to global atomic state, and owning colorop.
- `struct drm_colorop_funcs` currently provides a destroy hook.
- `struct drm_colorop` stores device/list/index/base object state, associated plane, current state, type, next link, properties, LUT sizes/interpolation, blob property, and function table.
- APIs initialize specific colorop types, find objects by ID, duplicate/destroy/reset atomic state, clean up pipelines, iterate colorops, retrieve enum names, and set the next property.

## Control flow
Drivers create colorops during plane initialization, link them into a pipeline, expose read-only type/size/interpolation/next properties plus mutable bypass/data/multiplier properties, and attach them to plane atomic state. Userspace sets a plane color pipeline and per-colorop state. Atomic helpers duplicate colorop state, validate through driver logic, and commit it with plane programming.

## Dependencies
The header includes DRM mode object, mode, and property headers. It depends on mode-config colorop lists, plane state, atomic state arrays from `drm_atomic.h`, property blobs, file/lease object lookup, and UAPI enum values for `drm_colorop_type` and interpolation types.

## Integration points
`drm_atomic.h` includes colorop state arrays and iteration macros. `drm_atomic_uapi.h` exposes `drm_atomic_set_colorop_for_plane()`. Plane drivers use the init helpers to publish hardware color pipelines to compositors.

## Risks
Colorops are locked with their associated plane rather than independently, so callers must preserve that locking model. Blob interpretation is type-specific and can be invalid if userspace supplies the wrong size or format. Bypass must always be supported when the property exists, enabling compositors to fall back from hardware constraints.

## Test/build signals
Build coverage comes from drivers enabling plane color pipeline support. Runtime signals include property enumeration for colorop objects, atomic color pipeline commits, bypass behavior, blob size validation for LUT/CTM/3D LUT data, and color output tests comparing expected transfer functions.
