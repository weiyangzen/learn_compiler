# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cik_ih.h

## Purpose
`cik_ih.h` publishes the CIK interrupt handler IP block descriptor for registration by CIK common code.

## Important APIs/data structures
The only declared symbol is `extern const struct amdgpu_ip_block_version cik_ih_ip_block`, which describes the IH block type, version, and lifecycle callbacks implemented in `cik_ih.c`.

## Control flow
The header has no runtime control flow and is protected by `__CIK_IH_H__`.

## Dependencies
Consumers must have `struct amdgpu_ip_block_version` declared through AMDGPU core headers. The implementation depends on the CIK interrupt ring registers and AMDGPU IH/IRQ infrastructure.

## Integration points
`cik.c` includes this header and adds `cik_ih_ip_block` to the device IP list for all supported CIK ASICs before blocks that register interrupt sources.

## Risks
The header intentionally exposes only the IP block object. If the symbol is omitted from the build or not added in the right IP order, later interrupt source registration and processing will fail.

## Test/build signals
Successful linking of `cik_set_ip_blocks` against `cik_ih_ip_block` is the primary build signal. Runtime validation is IH block initialization and interrupt delivery for downstream IP blocks.
