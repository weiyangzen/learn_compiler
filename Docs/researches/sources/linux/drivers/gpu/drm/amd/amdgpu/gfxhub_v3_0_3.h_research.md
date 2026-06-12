# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.h

## Purpose
This header exposes the GFXHUB v3.0.3 function table for GC 11.0.3-specific graphics VM hub setup.

## Important APIs/data structures
The sole declaration is `gfxhub_v3_0_3_funcs`, typed as `const struct amdgpu_gfxhub_funcs`.

## Control flow
Only the include guard has structural flow; no code executes from this header.

## Dependencies
The includer must provide the declaration of `struct amdgpu_gfxhub_funcs` before this header is parsed.

## Integration points
GMC v11 code uses this symbol when IP-version selection identifies a GFXHUB v3.0.3 register layout.

## Risks
The header is intentionally thin, so it cannot validate type visibility or hardware match. Incorrect selection would call a function table programmed for the wrong register map.

## Test/build signals
Compiler and linker coverage around `gfxhub_v3_0_3_funcs` confirm the interface. Hardware initialization on matching GC 11.0.3 devices provides runtime coverage.
