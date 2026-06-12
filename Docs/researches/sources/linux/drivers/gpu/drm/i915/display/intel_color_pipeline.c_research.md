# Research: sources/linux/drivers/gpu/drm/i915/display/intel_color_pipeline.c

## Purpose
`intel_color_pipeline.c` creates DRM plane color pipeline properties for i915 HDR planes. It exposes ordered DRM color operations representing pre-CSC LUT, CSC, optional 3D LUT, and post-CSC LUT blocks.

## Important APIs/Data Structures
- `intel_color_pipeline_plane_init(struct drm_plane *plane, enum pipe pipe)` is the exported initializer.
- `MAX_COLOR_PIPELINES`, `MAX_COLOROP`, `PLANE_DEGAMMA_SIZE`, and `PLANE_GAMMA_SIZE` define the currently exposed one-pipeline, up-to-four-operation shape.
- `xe3plpd_primary_plane_pipeline` includes `INTEL_PLANE_CB_PRE_CSC_LUT`, `INTEL_PLANE_CB_CSC`, `INTEL_PLANE_CB_3DLUT`, and `INTEL_PLANE_CB_POST_CSC_LUT`.
- `hdr_plane_pipeline` excludes the 3D LUT block.
- `intel_colorop_funcs` supplies `.destroy = intel_colorop_destroy` for DRM colorop lifetime.

## Control Flow
- `intel_color_pipeline_plane_init()` exits early unless the plane is an HDR plane according to `icl_is_hdr_plane()`.
- `_intel_color_pipeline_plane_init()` chooses a pipeline array based on `plane_has_3dlut()`, creates each `intel_colorop`, initializes the matching DRM colorop object, links it to the previous operation with `drm_colorop_set_next_property()`, and returns the first operation as a property enum entry.
- The top-level initializer creates the plane color pipeline property with `drm_plane_create_color_pipeline_property()` and frees temporary enum names.
- Failure unwinds any already created colorops using `intel_colorop_destroy()`.

## Dependencies
- Depends on DRM colorop helpers for 1D LUT, CTM 3x4, 3D LUT, next-property linking, and plane pipeline property creation.
- Uses `intel_color_crtc_has_3dlut()` from `intel_color.c`, `intel_colorop_create()`/`destroy()` from `intel_colorop.c`, `intel_display_types.h`, and `skl_universal_plane.h`.
- Uses display version and plane type checks to decide whether 3D LUT is exposed.

## Integration Points
- Called from plane initialization so userspace sees color pipeline capabilities on supported HDR planes.
- The colorop IDs map to plane programming in `intel_color_plane_program_pipeline()`.
- The file intentionally exposes 3D LUT only on the primary plane even though the hardware block can be bound more broadly, avoiding impossible multi-plane enablement combinations in userspace.

## Risks
- The fixed `MAX_COLOROP` must stay at least as large as the longest pipeline array.
- If the UAPI gains a way to represent shared color blocks, the primary-plane-only 3D LUT policy may need revision.
- Allocation of `list->name` with `kasprintf()` is unchecked after successful colorop creation; a NULL name may stress downstream DRM property creation behavior.
- Incorrect destroy ordering would leak colorop allocations or leave partially linked DRM objects.

## Test/Build Signals
- Build coverage checks colorop helper signatures and enum names.
- Runtime tests should inspect HDR and non-HDR planes, primary versus non-primary planes on display version 35+, and property order/next links.
- Error-injection or allocation-failure tests should verify cleanup of partially built pipelines.
