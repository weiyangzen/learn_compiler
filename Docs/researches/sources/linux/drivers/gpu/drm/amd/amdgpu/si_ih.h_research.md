# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si_ih.h

## Purpose
`si_ih.h` publishes the SI interrupt handler IP block descriptor.

## Important APIs/data structures
- Declares `extern const struct amdgpu_ip_block_version si_ih_ip_block`, implemented in `si_ih.c`.

## Control flow
This header contains no runtime logic. It supplies the symbol declaration needed by SI common initialization.

## Dependencies
Includers must know `struct amdgpu_ip_block_version` through AMDGPU core declarations.

## Integration points
`si.c` includes this header and adds `si_ih_ip_block` to the device IP block array for SI ASICs.

## Risks
The header is intentionally minimal. The main risk is build or link failure if the declaration and implementation are not compiled together.

## Test/build signals
Successful linking of SI AMDGPU objects is the main build signal. Runtime confirmation is that the SI IH lifecycle is invoked as part of IP block initialization.
