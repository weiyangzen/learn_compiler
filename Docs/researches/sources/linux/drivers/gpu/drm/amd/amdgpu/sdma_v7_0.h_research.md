# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.h

## Purpose
`sdma_v7_0.h` publishes the SDMA 7.0 AMDGPU IP block interfaces so other AMDGPU initialization code can register and call the SDMA 7.0 implementation.

## Important APIs/data structures
The header declares `extern const struct amd_ip_funcs sdma_v7_0_ip_funcs` and `extern const struct amdgpu_ip_block_version sdma_v7_0_ip_block`. The implementation of both objects is in `sdma_v7_0.c`; the first is the lifecycle callback table and the second identifies the IP block as SDMA major 7, minor 0, revision 0.

## Control flow
The header has no runtime control flow. Its only compile-time control flow is the `__SDMA_V7_0_H__` include guard.

## Dependencies
Consumers must have visible definitions for `struct amd_ip_funcs` and `struct amdgpu_ip_block_version` from AMDGPU core headers before dereferencing the declared objects. The implementation behind these declarations depends on SDMA firmware, register programming, ring scheduling, VM PTE updates, buffer movement, IRQ handling, MES reset/user-queue support, and diagnostic dump support.

## Integration points
AMDGPU IP setup code includes this header to add `sdma_v7_0_ip_block` to an ASIC's IP block list or otherwise reference `sdma_v7_0_ip_funcs`. Runtime users generally do not include this header directly; they interact through generic AMDGPU IP, ring, VM, buffer, and IRQ callback tables installed by `sdma_v7_0.c`.

## Risks
The header exposes only global objects, so link-time symbol correctness is the main risk. A missing implementation object, mismatched declaration, or wrong IP block selection would prevent SDMA 7.0 lifecycle callbacks from being registered for the target ASIC.

## Test/build signals
Successful compilation and linking of the AMDGPU IP table against `sdma_v7_0_ip_funcs` and `sdma_v7_0_ip_block` are the primary build signals. Runtime signals come from the implementation: firmware load, ring initialization, ring and IB tests, trap/user-fence IRQ handling, copy/fill operations, and IP dump output.
