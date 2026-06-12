# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.h

## Purpose
`sdma_v7_1.h` publishes the SDMA 7.1 AMDGPU IP block and XCP callback interfaces so AMDGPU initialization and partitioning code can register the SDMA 7.1 implementation.

## Important APIs/data structures
The header declares `extern const struct amd_ip_funcs sdma_v7_1_ip_funcs`, `extern const struct amdgpu_ip_block_version sdma_v7_1_ip_block`, and `extern struct amdgpu_xcp_ip_funcs sdma_v7_1_xcp_funcs`. The first two expose the normal AMDGPU IP lifecycle table and SDMA 7.1 block descriptor; the XCP table exposes partition-aware suspend/resume callbacks implemented in `sdma_v7_1.c`.

## Control flow
The header has no runtime control flow. Its only compile-time control flow is the `__SDMA_V7_1_H__` include guard.

## Dependencies
Consumers need AMDGPU declarations for `struct amd_ip_funcs`, `struct amdgpu_ip_block_version`, and `struct amdgpu_xcp_ip_funcs`. The implementation behind these declarations depends on SDMA 7.1 firmware loading, GC 12.1 register programming, ring scheduling, VM PTE updates, buffer movement, IRQ handling, MES/user-queue integration, XCC-aware register normalization, and XCP instance-mask control.

## Integration points
AMDGPU IP setup code includes this header to register `sdma_v7_1_ip_block` or directly reference `sdma_v7_1_ip_funcs`. XCP/partitioning code includes it to use `sdma_v7_1_xcp_funcs` for per-instance suspend and resume. Most runtime users interact indirectly through generic AMDGPU IP, ring, VM, buffer, IRQ, and XCP callback tables installed by `sdma_v7_1.c`.

## Risks
Because this header exposes global callback objects, correctness depends on matching the declarations to the linked implementation and registering the block only for compatible hardware. The non-const `sdma_v7_1_xcp_funcs` declaration exposes a mutable global callback table, so accidental modification by a consumer would affect partition suspend/resume behavior.

## Test/build signals
Successful compilation and linkage against `sdma_v7_1_ip_funcs`, `sdma_v7_1_ip_block`, and `sdma_v7_1_xcp_funcs` are the direct build signals. Runtime validation comes from the implementation: firmware load, per-instance ring initialization, ring and IB tests, trap IRQ handling, XCP suspend/resume, copy/fill operations, reset flows, and diagnostic register dumps.
