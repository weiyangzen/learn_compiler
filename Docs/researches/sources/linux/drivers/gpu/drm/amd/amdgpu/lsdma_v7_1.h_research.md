# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/lsdma_v7_1.h

## Purpose
This header declares the LSDMA v7.1 function table.

## Important APIs/data structures
The exported declaration is `lsdma_v7_1_funcs`, a `const struct amdgpu_lsdma_funcs`. The implementation provides copy and fill callbacks but no memory power-gating callback.

## Control flow
The header has no executable logic. It allows version-specific dispatch code to reference the v7.1 operations.

## Dependencies
It includes `soc15_common.h`, matching the common register access environment.

## Integration points
The declaration integrates with AMDGPU LSDMA function selection for ASICs using the v7.1 LSDMA register layout.

## Risks
Consumers must not assume that all LSDMA versions provide identical callbacks. In particular, v7.1 omits `.update_memory_power_gating`.

## Test/build signals
Compilation of code referencing `lsdma_v7_1_funcs` is the direct signal. Runtime validation is through the C file's PIO copy and fill paths.
