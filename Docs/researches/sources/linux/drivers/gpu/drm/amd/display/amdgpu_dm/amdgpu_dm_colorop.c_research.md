# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_colorop.c

## Purpose

`amdgpu_dm_colorop.c` builds the default DRM plane color pipeline advertised by AMDGPU DM. It defines which DRM colorop transfer functions are supported for degamma, shaper, and blend stages, and constructs an ordered chain of colorops on a DRM plane.

The file is focused on pipeline creation and lifetime hookup, while actual atomic colorop state translation is handled in `amdgpu_dm_color.c`.

## Important APIs and Data Structures

The exported masks are `amdgpu_dm_supported_degam_tfs`, `amdgpu_dm_supported_shaper_tfs`, and `amdgpu_dm_supported_blnd_tfs`. They advertise supported DRM 1D curve types for each pipeline stage.

The only exported function is `amdgpu_dm_initialize_default_pipeline(struct drm_plane *plane, struct drm_prop_enum_list *list)`. It allocates `struct drm_colorop` objects, initializes them with DRM helpers, links each stage through `drm_colorop_set_next_property`, and fills the enum-list entry used to expose the pipeline.

`dm_colorop_funcs` currently only supplies `.destroy = drm_colorop_destroy`, delegating object cleanup to the DRM colorop helper.

Important constants are `MAX_COLOR_PIPELINE_OPS` for the temporary allocation array and `LUT3D_SIZE` set to 17 for the advertised 3D LUT cube dimension.

## Control Flow

The pipeline initialization starts by checking DC hardware capabilities through `adev->dm.dc->caps.color.dpp.hw_3d_lut` and `adev->dm.dc->caps.color.mpc.preblend`. That decides whether shaper and 3D LUT stages are included.

The function always creates, in order, a degamma 1D curve, a multiplier, and a 3x4 CTM. If 3D LUT support exists, it then adds shaper 1D curve, shaper 1D LUT, and 3D LUT stages. It always finishes with blend 1D curve and blend 1D LUT stages.

After each successful stage initialization, the previous colorop is linked to the new one with `drm_colorop_set_next_property`. The first operation ID is saved in `list->type`, and a user-visible name is allocated as `"Color Pipeline <id>"`.

On allocation or initialization failure, the function logs allocation failures, destroys the partially built pipeline through `drm_colorop_pipeline_destroy(dev)`, and returns the error.

## Dependencies

The file includes DRM print, plane, property, and colorop headers, plus `amdgpu.h`, `amdgpu_dm_colorop.h`, and `dc.h`.

It depends on DRM colorop helper functions such as `drm_plane_colorop_curve_1d_init`, `drm_plane_colorop_mult_init`, `drm_plane_colorop_ctm_3x4_init`, `drm_plane_colorop_curve_1d_lut_init`, `drm_plane_colorop_3dlut_init`, and `drm_colorop_pipeline_destroy`.

It depends on `MAX_COLOR_LUT_ENTRIES` from the display-manager color constants and on AMD DC capability bits to decide whether the 3D LUT segment is legal to expose.

## Integration Points

Plane initialization code calls `amdgpu_dm_initialize_default_pipeline` to attach a `COLOR_PIPELINE` option to supported planes. The resulting chain is later consumed by `amdgpu_dm_update_plane_color_mgmt` in `amdgpu_dm_color.c`.

The supported transfer-function masks are shared with `amdgpu_dm_color.c`, which validates atomic colorop states against the advertised masks before mapping them to DC transfer functions.

The pipeline shape must stay synchronized with the traversal order in `amdgpu_dm_plane_set_colorop_properties`; if one file adds, removes, or reorders stages without updating the other, atomic color programming will fail or target the wrong DC block.

## Risks

Pipeline creation is hardware-dependent. Userspace will see different pipeline lengths depending on 3D LUT capability, so validation and userspace assumptions must account for both forms.

The temporary `ops` array is bounded by `MAX_COLOR_PIPELINE_OPS`. The current maximum pipeline length fits, but adding stages requires updating the bound.

`list->name` is allocated with `kasprintf` but not checked for `NULL`. A name allocation failure after successful colorop creation would return success with a missing name unless DRM core tolerates it.

Partial initialization cleanup destroys the whole device pipeline through `drm_colorop_pipeline_destroy(dev)`, so callers should not interleave unrelated pipeline construction in a way that makes broad cleanup surprising.

## Test and Build Signals

Build signals include successful compilation with DRM colorop APIs available and matching declarations in `amdgpu_dm_colorop.h`.

Runtime signals include planes exposing one color pipeline enum entry, the first colorop ID stored in `list->type`, and a correctly linked `next` chain. Hardware without 3D LUT capability should expose the shorter degamma/multiplier/CTM/blend pipeline.

Atomic colorop tests should verify that every advertised stage can be bypassed or programmed and that `amdgpu_dm_color.c` accepts the same order created here.
