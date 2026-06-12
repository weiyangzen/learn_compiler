# Research: sources/linux/drivers/gpu/drm/drm_colorop.c

## Purpose

This file implements DRM color operation objects and color pipelines for atomic plane color processing. It creates typed colorops, attaches their properties, manages colorop state, destroys color pipelines, exposes name helpers, and links operations with the immutable `NEXT` property.

## Important APIs/Data Structures

- Common initialization is handled by `drm_plane_colorop_init()`.
- Public colorop initializers are `drm_plane_colorop_curve_1d_init()`, `drm_plane_colorop_curve_1d_lut_init()`, `drm_plane_colorop_ctm_3x4_init()`, `drm_plane_colorop_mult_init()`, and `drm_plane_colorop_3dlut_init()`.
- Cleanup APIs are `drm_colorop_cleanup()`, `drm_colorop_destroy()`, and `drm_colorop_pipeline_destroy()`.
- State helpers include `drm_atomic_helper_colorop_duplicate_state()`, `drm_colorop_atomic_destroy_state()`, and `drm_colorop_reset()`.
- Pipeline linkage is set by `drm_colorop_set_next_property()`.
- Key properties include `TYPE`, optional `BYPASS`, immutable/atomic `NEXT`, `CURVE_1D_TYPE`, `SIZE`, `LUT1D_INTERPOLATION`, `LUT3D_INTERPOLATION`, blob `DATA`, and `MULTIPLIER`.

## Control Flow

- `drm_plane_colorop_init()` adds a `DRM_MODE_OBJECT_COLOROP`, attaches the property container, records device/plane/type/functions, adds the object to `mode_config.colorop_list`, assigns an index, and creates common properties.
- Type-specific initializers validate parameters, call the common initializer, create type-specific properties, attach defaults, store immutable data such as LUT size or interpolation type, and reset colorop state.
- `drm_colorop_create_data_prop()` creates the atomic blob `DATA` property used by LUT and matrix-style operations.
- Cleanup removes the colorop from the device list, decrements the count, and destroys current state. Default destroy additionally frees the object.
- Pipeline destroy walks `config->colorop_list` safely and calls each colorop's driver `destroy()` hook.
- State duplication shallow-copies the current state and takes a blob reference for `state->data`; state destruction drops that blob reference.
- Reset allocates a fresh default state, marks the operation bypassed by default, stores the backpointer, and copies the default 1D curve type when applicable.
- `drm_colorop_set_next_property()` updates both the exposed `NEXT` object property and the in-kernel `colorop->next` pointer.

## Dependencies

- DRM mode object and property APIs, mode-config colorop lists, plane objects, and atomic colorop state definitions.
- Driver-provided `struct drm_colorop_funcs`, especially the `destroy()` callback used by pipeline destruction.
- The feature is intended for atomic drivers and userspace that sets `DRM_CLIENT_CAP_PLANE_COLOR_PIPELINE`.

## Integration Points

- Plane initialization code builds one or more color pipelines by creating colorops for a plane and linking them with `drm_colorop_set_next_property()`.
- Userspace discovers and selects pipelines through plane color pipeline properties and programs individual colorop properties atomically.
- Atomic state code uses the duplicate/reset/destroy helpers when building commits that include color operation changes.
- Existing plane color properties such as `COLOR_ENCODING` and `COLOR_RANGE` are superseded when userspace enables the color pipeline client capability.

## Risks

- Several initializer error paths return immediately after partial mode-object or property creation; callers and driver destroy paths must be robust to partially initialized colorops.
- Pipeline lifetime depends on every colorop having a valid `funcs->destroy()` callback for `drm_colorop_pipeline_destroy()`.
- Default state sets `bypass = true`, so drivers/userspace must explicitly program non-bypassed behavior where required.
- `NEXT` is exposed as immutable, so pipeline topology is expected to be fixed after construction even though the helper sets it during initialization.
- The color pipeline ABI is newer than legacy color management, so userspace capability negotiation and rejection of old color properties are important compatibility boundaries.

## Test/Build Signals

- Build signal is successful export of all colorop initializer, cleanup, destroy, pipeline destroy, and next-link helpers.
- Runtime signals include colorop mode objects in `mode_config.colorop_list` with expected `TYPE`, `BYPASS`, `NEXT`, `DATA`, `SIZE`, interpolation, curve, or multiplier properties.
- Tests should cover invalid 1D curve bitmasks, missing supported transfer functions, state duplication with `DATA` blobs, reset defaults, pipeline destroy order, and atomic userspace programming of linked colorops.
