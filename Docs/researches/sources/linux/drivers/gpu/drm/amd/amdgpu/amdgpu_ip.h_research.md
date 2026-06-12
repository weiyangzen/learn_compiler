# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.h

## Purpose
`amdgpu_ip.h` defines the shared AMDGPU IP-block abstraction used by the device initialization, power management, and feature-query paths. It names hardware IP blocks, encodes IP versions, and declares the common structures and helper APIs implemented in `amdgpu_ip.c`.

## Important APIs/Data Structures
- `enum amd_hw_ip_block_type` assigns driver hardware IDs such as `GC_HWIP`, `SDMA0_HWIP`, `VCN_HWIP`, `JPEG_HWIP`, `MMHUB_HWIP`, and `ISP_HWIP`.
- `IP_VERSION*` macros pack and unpack major/minor/revision/variant/subrevision fields.
- `struct amdgpu_ip_map_info` stores logical-to-device instance maps and callback pointers.
- `struct amdgpu_ip_block_status` tracks `valid`, `sw`, `hw`, `late_initialized`, and `hang`.
- `struct amdgpu_ip_block_version` binds an AMD IP type and version to `struct amd_ip_funcs`.
- `struct amdgpu_ip_block` combines status, version, and owning `amdgpu_device`.

## Control Flow
The header itself has no executable flow, but it defines the contract used by IP discovery and lifecycle code. Individual ASIC/IP files publish `amdgpu_ip_block_version` instances. Device setup adds them to `adev->ip_blocks`, then generic management code calls function pointers from `version->funcs` based on the block status and type.

## Dependencies
The header includes `amd_shared.h` for shared enums and function contracts such as `enum amd_ip_block_type`, `enum amd_clockgating_state`, `enum amd_powergating_state`, and `struct amd_ip_funcs`. It forward-declares `struct amdgpu_device` to avoid pulling in the full device definition.

## Integration Points
All AMDGPU IP implementations use this header to publish block versions and consume status helpers. KMS info queries, reset handling, suspend/resume, clockgating, and feature detection all operate through these structures. The version macros also integrate with firmware naming and IP discovery helpers.

## Risks
Several aliases are intentional: `VCN_HWIP` equals `UVD_HWIP`, and `JPEG_HWIP` equals `VCN_HWIP`. Callers must understand that JPEG can be represented through VCN hardware IDs in some contexts. `HWIP_MAX_INSTANCE` and `MAX_HWIP` bound static arrays, so new hardware IDs or high instance counts require synchronized updates. The header exposes function pointers without enforcing non-null callbacks.

## Test/Build Signals
Compiler errors will catch most enum, prototype, and struct layout mismatches. Runtime validation should focus on new hardware ID additions, IP version packing/unpacking, harvested block behavior, and multi-instance maps. Sparse builds can also catch missing forward declarations or wrong function pointer signatures.
