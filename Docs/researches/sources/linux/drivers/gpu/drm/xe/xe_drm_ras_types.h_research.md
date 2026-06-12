# Research: sources/linux/drivers/gpu/drm/xe/xe_drm_ras_types.h

## Purpose
`xe_drm_ras_types.h` defines Xe-side data structures for DRM RAS error counters.

## Important APIs/data structures
`enum hardware_error` names correctable, nonfatal, and fatal hardware error categories. `struct xe_drm_ras_counter` pairs an error component name with an atomic counter. `struct xe_drm_ras` stores the DRM RAS node array and per-severity counter arrays indexed by `DRM_XE_RAS_ERR_SEV_MAX`.

## Control flow
The file is declarative. Runtime code in `xe_drm_ras.c` allocates and fills `xe_drm_ras.info[]`, registers `xe_drm_ras.node[]`, and reads `atomic_t counter` values through DRM RAS query callbacks.

## Dependencies
It includes Linux atomic support and `drm/xe_drm.h` for RAS severity/component constants. It forward-declares `struct drm_ras_node`.

## Integration points
`struct xe_device` embeds `struct xe_drm_ras`, making the RAS state available to probe and hardware error reporting paths.

## Risks
The `hardware_error` enum is separate from DRM severity constants, so future code must not mix the two indexes accidentally. Counter arrays must be allocated for every severity before query callbacks are exposed.

## Test/build signals
Build coverage validates UAPI constants and structure visibility. Runtime signals are successful counter allocation and atomic reads through DRM RAS.
