# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.h

## Purpose
This header declares the MMHUB 3.3 function table.

## Important APIs/Data Structures
It exports `extern const struct amdgpu_mmhub_funcs mmhub_v3_3_funcs;`, implemented in `mmhub_v3_3.c`.

## Control Flow
There is no runtime control flow; the include guard only prevents multiple inclusion.

## Dependencies
The header assumes the consumer already has `struct amdgpu_mmhub_funcs` declared by AMDGPU core headers.

## Integration Points
ASIC discovery and setup code uses this symbol to attach the MMHUB 3.3 implementation. The C implementation includes this header so the exported definition matches the declaration.

## Risks
The only practical risk is dependency ordering or link configuration: a translation unit can reference the symbol only if the implementation object is built and linked.

## Test/Build Signals
Compilation of code that includes this header and link resolution of `mmhub_v3_3_funcs` are the relevant signals. Runtime behavior belongs to the C implementation.
