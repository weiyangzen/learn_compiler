# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.h

## Purpose
This header publishes the GFXHUB v3.0 function table to code that initializes GC 11 graphics VM hubs.

## Important APIs/data structures
It declares `gfxhub_v3_0_funcs` as `const struct amdgpu_gfxhub_funcs`.

## Control flow
There is no runtime logic beyond the include guard.

## Dependencies
The file depends on prior visibility of `struct amdgpu_gfxhub_funcs`; it has no local includes.

## Integration points
GMC v11 initialization code can bind `adev->gfxhub.funcs` to `&gfxhub_v3_0_funcs` for compatible GC 11 hardware.

## Risks
The header does not encode hardware compatibility, so selection remains the responsibility of the GMC/IP-version switch code. Include order must provide the structure type.

## Test/build signals
Successful compilation and linking of GMC v11 code against `gfxhub_v3_0_funcs` are the primary signals. Runtime coverage comes from GART and VM hub initialization on v3.0 hardware.
