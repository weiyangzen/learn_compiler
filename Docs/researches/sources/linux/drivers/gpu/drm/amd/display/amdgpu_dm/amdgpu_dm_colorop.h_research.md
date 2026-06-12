# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_colorop.h

## Purpose

`amdgpu_dm_colorop.h` is the public header for AMDGPU DM plane color-pipeline setup. It exposes the transfer-function capability masks and the default pipeline initialization routine implemented in `amdgpu_dm_colorop.c`.

## Important APIs and Data Structures

The header declares three `u64` masks: `amdgpu_dm_supported_degam_tfs`, `amdgpu_dm_supported_shaper_tfs`, and `amdgpu_dm_supported_blnd_tfs`. These masks are interpreted as `BIT(DRM_COLOROP_1D_CURVE_...)` sets.

It declares `amdgpu_dm_initialize_default_pipeline(struct drm_plane *plane, struct drm_prop_enum_list *list)`, which creates and links DRM colorops for a plane and fills the enum-list entry used to expose the pipeline through DRM properties.

The header itself declares no new structures. It relies on DRM types `struct drm_plane` and `struct drm_prop_enum_list` being visible to including files.

## Control Flow

This file has no runtime control flow. Its role is compile-time linkage between the colorop creator and color-management translator.

The intended flow is that plane setup includes this header, calls `amdgpu_dm_initialize_default_pipeline`, and later atomic color-management code uses the exported masks to validate user-selected colorop curve types.

## Dependencies

The header uses the kernel `u64` type and DRM plane/property types. It is included by `amdgpu_dm_colorop.c` for definitions and by `amdgpu_dm_color.c` for the supported transfer-function masks.

The specific DRM colorop enum values are not included directly here but are required by the implementation that defines the masks.

## Integration Points

`amdgpu_dm_colorop.c` provides all symbols declared here. `amdgpu_dm_color.c` consumes the masks to validate degamma, shaper, and blend colorops during atomic commits.

Plane initialization code outside this subset should call the declared initializer when a plane should advertise AMD's default color pipeline.

## Risks

Because the header does not include the DRM headers defining `struct drm_plane` and `struct drm_prop_enum_list`, it assumes include-order coverage from users. Adding this header to a new source file may require including the appropriate DRM headers first.

The masks are shared contracts. If their meaning diverges from the initialized colorop stages or the translation logic, userspace can be offered curves that the commit path rejects or misprograms.

## Test and Build Signals

Compilation verifies that all including files have the required type declarations and that the extern symbols match the definitions in `amdgpu_dm_colorop.c`.

Functional signals come from plane color-pipeline exposure and atomic commits using each supported transfer-function bit declared through the masks.
