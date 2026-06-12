# Research: sources/linux/drivers/gpu/drm/amd/acp/Makefile

## Purpose

This Makefile fragment identifies the AMD ACP hardware-control source files that are compiled as part of the AMDGPU DRM driver.

## Important APIs/Data Structures

The key variable is `AMD_ACP_FILES := $(AMDACPPATH)/acp_hw.o`, which points the parent AMDGPU build at the ACP hardware initialization object.

## Control Flow

The file does not add objects directly with `obj-*`; instead, it defines a variable for the parent AMDGPU Makefile to include in its aggregate object list. This reflects ACP being a sub-component of AMDGPU rather than a separate module here.

## Dependencies

It depends on the parent build defining `AMDACPPATH`. Compile-time inclusion is controlled by `CONFIG_DRM_AMD_ACP` and AMDGPU's higher-level Makefiles outside this listed file set.

## Integration Points

`AMD_ACP_FILES` integrates `acp_hw.o` into AMDGPU. The corresponding header `include/acp_gfx_if.h` exposes `amd_acp_hw_init()` to AMDGPU code.

## Risks

Because the fragment only defines a variable, missing or inconsistent parent Makefile inclusion would silently omit ACP hardware code. A wrong `AMDACPPATH` value would point at the wrong object path.

## Test/Build Signals

Expected build signals are `acp_hw.o` being present in the AMDGPU object list when ACP support is enabled and no standalone ACP module being produced from this fragment alone.
