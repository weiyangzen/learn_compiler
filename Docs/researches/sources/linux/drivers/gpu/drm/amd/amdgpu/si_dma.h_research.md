# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si_dma.h

## Purpose
`si_dma.h` publishes the SI SDMA IP block descriptor to the rest of the AMDGPU SI stack.

## Important APIs/data structures
- Declares `extern const struct amdgpu_ip_block_version si_dma_ip_block`, implemented in `si_dma.c`.

## Control flow
The header contains no executable logic. Its only role is to let SI common code add the SDMA block during device initialization.

## Dependencies
Includers must have `struct amdgpu_ip_block_version` visible through AMDGPU core headers.

## Integration points
`si.c` includes this header and passes `&si_dma_ip_block` to `amdgpu_device_ip_block_add` for SI-family chips.

## Risks
If the declaration diverges from the implementation or the object is omitted from the build, SI IP block registration will fail at link time. The header intentionally exposes no ring internals, keeping SDMA behavior encapsulated in `si_dma.c`.

## Test/build signals
The main signal is successful link of SI AMDGPU objects. Runtime confirmation is that `si_set_ip_blocks` can add the SDMA block and SDMA lifecycle callbacks execute.
