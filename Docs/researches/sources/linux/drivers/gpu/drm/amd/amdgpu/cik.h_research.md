# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cik.h

## Purpose
`cik.h` declares the small shared interface for CIK common support used by other AMDGPU IP blocks.

## Important APIs/data structures
The header defines `CIK_FLUSH_GPU_TLB_NUM_WREG`, declares `cik_srbm_select`, `cik_set_ip_blocks`, and `legacy_doorbell_index_init`. The functions operate on `struct amdgpu_device` and expose CIK register-instance selection plus IP block registration.

## Control flow
The header contains no runtime control flow. Its include guard is `__CIK_H__`.

## Dependencies
Including files must provide `struct amdgpu_device` and integer types such as `u32`. The implementation in `cik.c` depends on AMDGPU core and CIK register definitions; SDMA uses the TLB flush write count from this header.

## Integration points
`cik_set_ip_blocks` is used during device discovery/initialization to populate the AMDGPU IP block list. `cik_srbm_select` is called by blocks such as SDMA when programming VMID- or queue-indexed registers. `legacy_doorbell_index_init` is exposed as an ASIC callback through CIK common setup.

## Risks
The header intentionally hides most CIK common internals. Callers must restore SRBM selection after selecting instances, because the function programs global register selection state. The TLB flush write-count constant must remain consistent with the GMC flush sequence emitted by rings.

## Test/build signals
Compile/link success verifies that the implementation and users agree on these symbols. Runtime validation is indirect through successful IP block registration and correct behavior of code that temporarily changes SRBM register indexing.
