# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.h

## Purpose
This header publishes the GFXHUB v1.0 function table to the AMDGPU memory-controller code. It is a narrow interface file: it does not implement register programming itself, but lets other compilation units bind an ASIC generation to the v1.0 graphics VM hub operations.

## Important APIs/data structures
The only exported symbol is `gfxhub_v1_0_funcs`, declared as `const struct amdgpu_gfxhub_funcs`. The structure type is not defined here, so this header depends on consumers having already included the AMDGPU core definitions that declare `struct amdgpu_gfxhub_funcs`.

## Control flow
There is no runtime control flow in this header. Its include guard prevents duplicate declarations, and users include it to obtain the external function-table declaration.

## Dependencies
The file has no includes of its own. Its visible dependency is the AMDGPU core type namespace, especially `struct amdgpu_gfxhub_funcs`.

## Integration points
GMC initialization code can include this header and assign `adev->gfxhub.funcs` to `&gfxhub_v1_0_funcs` for hardware that uses GFXHUB v1.0. That function table is the bridge between broader GMC lifecycle code and the generation-specific GFXHUB register implementation.

## Risks
Because the header does not include the defining type, include order matters. A source file that includes this header without prior AMDGPU type declarations will fail to compile. A mismatch between this declaration and the implementation symbol would also break linking.

## Test/build signals
Build coverage is provided by any AMDGPU object that includes this header and references `gfxhub_v1_0_funcs`. There are no direct unit-test hooks; useful signals are successful driver compilation and link resolution of the external function table.
