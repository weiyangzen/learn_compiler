# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.h

## Purpose
`psp_v10_0.h` is the public header for PSP v10 callback registration.

## Important APIs/Data Structures
It includes `amdgpu_psp.h` and declares `void psp_v10_0_set_psp_funcs(struct psp_context *psp);`.

## Control Flow
The header has no runtime control flow. Callers include it and call the setter during PSP IP discovery or version-specific setup.

## Dependencies
The only direct dependency is the `struct psp_context` definition from `amdgpu_psp.h`.

## Integration Points
The declaration links common PSP initialization code to the v10 function table implemented in `psp_v10_0.c`.

## Risks
Because this header exposes only one setter, any missing function-table entry must be caught in the `.c` file or by runtime behavior. Include guard correctness is important for repeated AMDGPU includes.

## Test/Build Signals
Build failures would occur if common PSP code calls the setter without this declaration or if `struct psp_context` changes incompatibly.
