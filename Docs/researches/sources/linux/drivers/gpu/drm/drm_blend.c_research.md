# Research: sources/linux/drivers/gpu/drm/drm_blend.c

## Purpose
`drm_blend.c` defines DRM core helpers for plane composition and blending properties. It creates standard plane properties for alpha, rotation/reflection, z-position, blend mode, and CRTC background color, and provides z-position normalization for atomic checks.

## Important APIs/Data Structures
- `drm_plane_create_alpha_property()` creates the mutable `alpha` range property and initializes plane state to opaque.
- `drm_plane_create_rotation_property()` creates the `rotation` bitmask property for rotate and reflect flags, validates initial/supported values, and initializes plane state.
- `drm_rotation_simplify()` rewrites unsupported reflection/rotation combinations into an equivalent form when possible.
- `drm_plane_create_zpos_property()` and `drm_plane_create_zpos_immutable_property()` create mutable or immutable `zpos` properties and initialize `zpos` plus `normalized_zpos`.
- `drm_atomic_normalize_zpos()` recalculates unique per-CRTC normalized z-order values for active planes.
- `drm_plane_create_blend_mode_property()` creates the `pixel blend mode` enum property, requiring support for pre-multiplied alpha.
- `drm_crtc_attach_background_color_property()` attaches the CRTC background color property with an opaque black default.

## Control Flow
Property creation helpers allocate DRM properties, attach them to the plane or CRTC base object with a default value, store the property pointer on the object, and update live state if it already exists. Rotation creation validates that at least one rotation is supported, that the initial rotation contains one rotation bit, and that the initial value is contained in the supported mask.

Z-position normalization first scans changed planes for zpos differences and marks the new CRTC state as `zpos_changed`. It then walks changed CRTCs whose plane masks or zpos flags changed, obtains atomic plane state for all planes in the CRTC plane mask, sorts them by user-visible `zpos` and then plane object ID, assigns dense `normalized_zpos` values starting at zero, and marks the CRTC state as changed. This gives drivers stable hardware-friendly ordering even when userspace-visible zpos values have gaps or ties.

## Dependencies
The file depends on DRM atomic state iteration, blend property declarations, DRM device/mode-config structures, property creation and attachment helpers, debug printing, Linux slab allocation, and `sort()`. It includes `drm_crtc_internal.h` for internal property support.

## Integration Points
Drivers call these helpers during plane and CRTC initialization to expose standard composition properties to userspace. `drm_atomic_state_helper.c` initializes the corresponding state fields during reset, `drm_atomic_uapi.c` reads and writes the properties through atomic property handlers, and `drm_atomic_helper_check()` invokes `drm_atomic_normalize_zpos()` when `dev->mode_config.normalize_zpos` is enabled. Driver atomic check/commit code consumes `alpha`, `rotation`, `pixel_blend_mode`, `zpos`, `normalized_zpos`, and CRTC `background_color` from atomic state.

## Risks
All planes should expose a zpos property if any plane does; otherwise userspace and normalization behavior can become inconsistent. Equal user zpos values are resolved by plane object ID, which is deterministic but may not match hardware expectations unless drivers document or constrain the property ranges. Mutable zpos normalization can add plane states to the transaction, widening the atomic change set. Blend mode creation rejects configurations that omit pre-multiplied alpha because existing userspace assumes that default. Rotation simplification may still return an unsupported transform, so callers must validate the result against hardware support.

## Test/Build Signals
Build signals include successful DRM core compilation with property and atomic support. Runtime validation should cover property enumeration in userspace, alpha defaults, rotation/reflection value rejection and simplification, mutable and immutable zpos creation, normalized zpos ordering with ties and plane-mask changes, blend-mode property creation failure when pre-multiplied support is missing, and background color default/readback on CRTCs that attach the property.
