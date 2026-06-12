# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_reg_access.h

## Purpose
This header defines the AMDGPU register access abstraction used by the driver to read and write direct MMIO, indirect register spaces, PCIe indexed registers, and SMN base mappings. It provides the callback types, grouped register-access containers, and exported helper prototypes implemented by `amdgpu_reg_access.c`.

## Important APIs/Data Structures
Important typedefs include 32-bit, 64-bit, extended-address, block-indexed, and SMN-base callbacks: `amdgpu_rreg_t`, `amdgpu_wreg_t`, `amdgpu_rreg_ext_t`, `amdgpu_wreg_ext_t`, `amdgpu_rreg64_t`, `amdgpu_wreg64_t`, and `amdgpu_reg_get_smn_base64_t`. The key containers are `struct amdgpu_reg_ind`, `struct amdgpu_reg_ind_blk`, `struct amdgpu_reg_pcie_ind`, `struct amdgpu_reg_smn_ext`, and aggregate `struct amdgpu_reg_access`.

## Control Flow
The header itself contains declarations only. At runtime, ASIC setup code is expected to populate callback fields under `struct amdgpu_reg_access`, and generic helpers then dispatch through those function pointers. The spinlocks embedded in the indirect register groups indicate that indexed address/data register pairs are shared resources and must be serialized.

## Dependencies
It depends on Linux `types.h`, `spinlock.h`, and AMD hardware IP block identifiers from `amdgpu_ip.h`. It forward-declares `struct amdgpu_device` so the callback ABI can be used without including the full device definition.

## Integration Points
`struct amdgpu_device` embeds or references this register-access state as `adev->reg`. Register macros and AMDGPU subsystems use these prototypes for SMC, UVD context, DIDT, CAC, audio endpoint, PCIe, SMN, generic MMIO, XCC-specific MMIO, indirect register access, and polling waits.

## Risks
Because the abstraction is callback based, missing callbacks degrade into unsupported-access behavior in the implementation. Function pointer signatures must stay synchronized with ASIC-specific providers. The public helpers mix dword-aligned register offsets and byte addresses, so callers must respect each function's unit convention.

## Test/Build Signals
Build signals are prototype/definition consistency and successful inclusion from AMDGPU core files. Runtime validation comes from device bring-up paths that initialize `adev->reg`, debugfs register reads/writes, PCIe indirect access, SR-IOV register paths, and timeout/error logs when unsupported accessors are used.
