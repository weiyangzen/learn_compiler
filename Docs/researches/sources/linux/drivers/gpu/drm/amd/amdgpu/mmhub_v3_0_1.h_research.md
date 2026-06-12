# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.h

## Purpose
This header declares the public MMHUB 3.0.1 function table for the AMDGPU driver.

## Important APIs/Data Structures
It exposes `extern const struct amdgpu_mmhub_funcs mmhub_v3_0_1_funcs;`. The concrete structure is defined in `mmhub_v3_0_1.c` and consumed by ASIC setup code that chooses the right MMHUB implementation.

## Control Flow
There is no executable flow. The include guard prevents duplicate declaration, and including this header lets another translation unit bind `adev->mmhub.funcs` or related dispatch state to the 3.0.1 implementation.

## Dependencies
The header relies on a visible declaration of `struct amdgpu_mmhub_funcs` from AMDGPU core headers included by consumers. It does not include those headers itself.

## Integration Points
The primary integration point is the MMHUB version selection path in AMDGPU initialization. `mmhub_v3_0_1.c` includes this header to keep the definition and declaration in sync.

## Risks
Because the header forward-declares a typed external object without including the struct definition, consumers must include the appropriate AMDGPU headers first. A mismatch between the declaration here and the definition in the C file would be caught at build or link time.

## Test/Build Signals
Successful compilation and linking of any ASIC support code referencing `mmhub_v3_0_1_funcs` confirms the declaration remains valid. There are no standalone runtime tests for this header.
