# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/lsdma_v7_0.h

## Purpose
This header exposes the LSDMA v7.0 operations table.

## Important APIs/data structures
The single exported declaration is `lsdma_v7_0_funcs`, a `const struct amdgpu_lsdma_funcs` implemented by `lsdma_v7_0.c`.

## Control flow
No runtime logic exists in this file. It is a versioned declaration point for selecting LSDMA v7.0 behavior.

## Dependencies
It includes `soc15_common.h`, matching the register access environment used by the implementation.

## Integration points
Device-specific AMDGPU initialization can include this header and install `lsdma_v7_0_funcs` as the LSDMA operation set.

## Risks
The header carries no capability description beyond the symbol name. Mis-selecting it for a non-v7.0 register layout would compile but produce incorrect register access at runtime.

## Test/build signals
Compilation confirms that the function table symbol is available. Runtime validation comes from copy/fill completion and memory power-gating behavior in the C file.
