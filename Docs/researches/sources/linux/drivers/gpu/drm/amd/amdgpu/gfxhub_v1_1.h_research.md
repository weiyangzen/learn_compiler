# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.h

## Purpose
This header declares the GFXHUB v1.1 XGMI discovery helper. It gives other AMDGPU source files a stable prototype for reading XGMI node information from GFXHUB v1.1 hardware.

## Important APIs/data structures
The single API is `int gfxhub_v1_1_get_xgmi_info(struct amdgpu_device *adev)`. The only visible data structure is `struct amdgpu_device`, referenced by pointer and expected to be declared before inclusion.

## Control flow
The header has no runtime flow. It consists of an include guard and one function declaration.

## Dependencies
There are no includes. Users must include AMDGPU core declarations before this header so `struct amdgpu_device` is known.

## Integration points
The declaration is consumed by GFXHUB or GMC code that wants to reuse v1.1 XGMI discovery logic. It is especially relevant to neighboring GFXHUB versions that share the same topology model or need a common helper.

## Risks
As with other minimal AMDGPU headers, the missing type include makes include order important. The function returns an error code, so callers need to propagate or handle `-EINVAL` from unsupported ASICs or invalid topology registers.

## Test/build signals
Build signals are compile-time prototype checks and link resolution against `gfxhub_v1_1.c`. Runtime validation comes from successful XGMI initialization on supported chips.
