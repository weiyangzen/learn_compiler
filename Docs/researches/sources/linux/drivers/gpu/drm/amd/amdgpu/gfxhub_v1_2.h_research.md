# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.h

## Purpose
This header exposes the GFXHUB v1.2 operations table and XCP hooks to AMDGPU GMC and partitioning code.

## Important APIs/data structures
It declares `gfxhub_v1_2_funcs` as `const struct amdgpu_gfxhub_funcs` and `gfxhub_v1_2_xcp_funcs` as `struct amdgpu_xcp_ip_funcs`. These tables are implemented in `gfxhub_v1_2.c`.

## Control flow
There is no runtime control flow. The include guard prevents repeated declarations.

## Dependencies
The header has no includes and therefore relies on includers to provide declarations for `struct amdgpu_gfxhub_funcs` and `struct amdgpu_xcp_ip_funcs`.

## Integration points
GMC code uses `gfxhub_v1_2_funcs` for generation-specific GFXHUB operations. XCP management registers `gfxhub_v1_2_xcp_funcs` to suspend and resume selected XCC partitions.

## Risks
Incorrect include order can leave the structure types undefined. Consumers must ensure this version is selected only for hardware whose register layout matches the implementation.

## Test/build signals
Compiler and linker checks validate that both external objects exist and have compatible types. Runtime coverage appears when GMC initialization binds the v1.2 table and XCP paths call the suspend/resume hooks.
