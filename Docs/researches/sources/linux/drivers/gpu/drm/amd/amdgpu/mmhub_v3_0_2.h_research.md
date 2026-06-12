# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.h

## Purpose
This header exposes the MMHUB 3.0.2 function table to the rest of AMDGPU.

## Important APIs/Data Structures
The single public symbol is `extern const struct amdgpu_mmhub_funcs mmhub_v3_0_2_funcs;`, implemented by `mmhub_v3_0_2.c`.

## Control Flow
The header has no runtime flow. Include guards prevent duplicate declarations during compilation.

## Dependencies
Consumers must already know `struct amdgpu_mmhub_funcs`, normally through `amdgpu.h` or related AMDGPU core headers.

## Integration Points
ASIC-specific initialization code can include this header and assign the MMHUB dispatch table for MMHUB 3.0.2 hardware. The C file includes the header to validate the exported symbol declaration.

## Risks
The header is minimal, so the main risk is dependency ordering: it does not include the type definition it references. Link failures will occur if the C implementation is not built for a configuration that references this symbol.

## Test/Build Signals
Successful compile and link of a configuration selecting `mmhub_v3_0_2_funcs` is the main signal. Runtime behavior is covered by the C implementation.
