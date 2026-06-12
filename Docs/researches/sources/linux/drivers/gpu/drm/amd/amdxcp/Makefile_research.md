# Research: sources/linux/drivers/gpu/drm/amd/amdxcp/Makefile

## Purpose

This Makefile builds the AMD XCP helper object for the AMDGPU DRM driver. It adds `amdgpu_xcp_drv.o` to the local `amdxcp.o` composite object when AMDGPU DRM support is enabled.

## Important APIs and Data Structures

- `amdxcp-y := amdgpu_xcp_drv.o` declares the source object that forms the composite.
- `obj-$(CONFIG_DRM_AMDGPU) += amdxcp.o` includes the composite object in the kernel build when `CONFIG_DRM_AMDGPU` is enabled.

## Control Flow

Kbuild evaluates the configuration guard. When `CONFIG_DRM_AMDGPU=y` or `m`, it builds `amdgpu_xcp_drv.c` into `amdxcp.o` and links it according to the parent AMDGPU build mode. When the config is disabled, nothing in this directory is built.

## Dependencies

The Makefile depends on the kernel Kbuild composite-object convention and the parent build including this directory. The compiled C file depends on DRM, platform device, and module infrastructure.

## Integration Points

The exported functions from `amdgpu_xcp_drv.c` are linked into the AMDGPU driver build and can be used by XCP-aware AMDGPU/KFD code that needs per-XCP DRM render devices.

## Risks

The build is tied only to `CONFIG_DRM_AMDGPU`; there is no narrower XCP-specific config guard in this file. If `amdgpu_xcp_drv.c` gains dependencies unavailable in some AMDGPU builds, this Makefile would need additional config conditions.

## Test and Build Signals

Build signals are the presence of `drivers/gpu/drm/amd/amdxcp/amdxcp.o` and successful symbol resolution for the exported XCP allocation/free/release helpers in AMDGPU-enabled builds. AMDGPU-disabled builds should skip the object.
