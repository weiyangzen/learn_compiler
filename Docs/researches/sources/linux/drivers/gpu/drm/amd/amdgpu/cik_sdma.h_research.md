# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cik_sdma.h

## Purpose
`cik_sdma.h` publishes the CIK SDMA IP block descriptor so CIK common code can add SDMA to the AMDGPU IP list.

## Important APIs/data structures
The only declared symbol is `extern const struct amdgpu_ip_block_version cik_sdma_ip_block`, implemented in `cik_sdma.c`.

## Control flow
The header has no runtime control flow and uses the `__CIK_SDMA_H__` include guard.

## Dependencies
Consumers need the AMDGPU IP block version type. The implementation behind the symbol depends on firmware loading, SDMA register definitions, ring scheduling, IRQ, VM PTE, and buffer movement infrastructure.

## Integration points
`cik.c` includes this header and adds `cik_sdma_ip_block` after the graphics block in the CIK IP sequence. Other files interact with SDMA through the generic AMDGPU ring, VM, and buffer callback tables installed during SDMA early init.

## Risks
The header exposes no per-function helpers, so all integration relies on the IP block object being linked and registered in the correct order. A missing or mismatched symbol prevents CIK devices from initializing SDMA.

## Test/build signals
Compile/link success of CIK IP block registration is the direct signal. Runtime validation comes from SDMA firmware load, ring tests, IB tests, copy/fill operations, and trap interrupt handling.
