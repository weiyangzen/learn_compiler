# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.h

## Purpose
This header declares the GFXHUB v2.1 function table for GC 10.3-era graphics VM hub support.

## Important APIs/data structures
The only symbol is `gfxhub_v2_1_funcs`, a `const struct amdgpu_gfxhub_funcs` implemented by `gfxhub_v2_1.c`.

## Control flow
The file contains only an include guard and an external declaration.

## Dependencies
No headers are included, so consumers must already know `struct amdgpu_gfxhub_funcs`.

## Integration points
GMC v10 code selects this table for GC 10.3 IP versions. Through the table, broader GMC code can invoke v2.1 GART, VM hub, fault, harvest, and power-transition helpers.

## Risks
The header cannot prevent selection for the wrong IP version. A missing implementation object or incompatible type definition would surface as a build or link failure.

## Test/build signals
Build and link resolution of `gfxhub_v2_1_funcs` are the main static signals. Runtime coverage appears when GC 10.3 devices initialize and call v2.1 GFXHUB callbacks.
