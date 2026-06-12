# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.h

## Purpose
This header declares the GFXHUB v2.0 function table for use by AMDGPU GMC generation code.

## Important APIs/data structures
The exported symbol is `gfxhub_v2_0_funcs`, typed as `const struct amdgpu_gfxhub_funcs`.

## Control flow
There is no executable control flow. The include guard only protects against duplicate declarations.

## Dependencies
The header assumes the includer has already declared `struct amdgpu_gfxhub_funcs`; it does not include AMDGPU core headers itself.

## Integration points
`gmc_v10_0.c` can assign `adev->gfxhub.funcs` to this table for GC 10.1-era hardware. The function table then drives GART enable/disable, VM page-table register setup, fault-default behavior, and GFXHUB initialization.

## Risks
The declaration is intentionally minimal, so type visibility depends on include order. Hardware selection code must choose this table only for compatible GFXHUB v2.0 register layouts.

## Test/build signals
Build coverage is supplied by GMC sources that include this header and link to `gfxhub_v2_0.c`. Runtime coverage is indicated by successful GART setup on v2.0 hardware.
