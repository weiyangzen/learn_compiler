# Research: sources/linux/drivers/gpu/drm/vkms/vkms_colorop.c

## Purpose
Creates the optional per-plane DRM color pipeline for VKMS. The pipeline models a fixed sequence of color operations that can be attached to a plane through the DRM color pipeline property.

## Important APIs/Data Structures
Uses `struct drm_colorop`, `struct drm_prop_enum_list`, `drm_plane_colorop_curve_1d_init`, `drm_plane_colorop_ctm_3x4_init`, `drm_colorop_set_next_property`, and `drm_plane_create_color_pipeline_property`. `supported_tfs` allows sRGB EOTF and inverse sRGB EOTF. `MAX_COLOR_PIPELINE_OPS` is four. `vkms_colorop_funcs` delegates destruction to `drm_colorop_destroy`.

## Control Flow
`vkms_initialize_colorops` calls the internal pipeline initializer, then creates and attaches the plane color pipeline property. The initializer allocates four operations in order: 1D curve, 3x4 CTM, 3x4 CTM, 1D curve. Each op allows bypass, and adjacent ops are linked through their `NEXT` property. On failure, initialized ops are cleaned up and freed. The property enum name is dynamically allocated and later freed after property creation.

## Dependencies
Depends on DRM colorop/property/plane APIs, memory allocation, and `vkms_drv.h`. Runtime interpretation of the pipeline occurs in `vkms_composer.c`.

## Integration Points
Called during plane initialization through the prototype in `vkms_drv.h` when a plane config requests a default pipeline. The resulting `color_pipeline` chain is consumed by the composer's pre-blend color transform path.

## Risks
Allocation and cleanup order must match the number of initialized ops. The file creates a single hard-coded pipeline shape; adding new operation types requires matching composer support or bypass behavior. The first operation id is exposed in the enum value, so property creation depends on successful DRM object initialization.

## Test/Build Signals
No build or KUnit run was executed. Related helper behavior is indirectly covered by `vkms_color_test.c`, but property creation itself needs DRM/KMS initialization coverage.
