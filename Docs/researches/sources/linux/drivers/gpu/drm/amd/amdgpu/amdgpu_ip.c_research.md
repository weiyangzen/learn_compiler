# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.c

## Purpose
`amdgpu_ip.c` provides common AMDGPU IP-block management helpers. It maps logical hardware instances to physical device instances, registers IP block versions into `adev->ip_blocks`, and centralizes common lifecycle/status operations such as suspend, resume, clockgating, powergating, idle waits, and validity checks.

## Important APIs/Data Structures
- `amdgpu_ip_map_init()` populates `adev->ip_map` for GC/XCC, SDMA, and VCN/JPEG instance masks.
- `amdgpu_device_ip_block_add()` appends an `amdgpu_ip_block_version` to the device block list unless a harvested VCN/JPEG block should be skipped.
- `amdgpu_ip_block_suspend()` and `amdgpu_ip_block_resume()` invoke per-block callbacks and update `status.hw`.
- `amdgpu_device_ip_get_ip_block()`, `amdgpu_device_ip_block_version_cmp()`, `amdgpu_device_ip_is_hw()`, and `amdgpu_device_ip_is_valid()` are query helpers.
- `ip_block_names[]` maps `enum amd_ip_block_type` values to log-friendly names.

## Control Flow
Initialization calls `amdgpu_ip_map_init()` after masks such as `adev->gfx.xcc_mask`, `adev->sdma.sdma_mask`, and `adev->vcn.inst_mask` are known. Logical-to-device conversion uses a lookup for GC, SDMA0, and VCN/JPEG and identity mapping for other IPs. IP registration validates the version pointer, filters harvested video blocks, logs the discovered block, assigns `adev`, and increments `num_ip_blocks`. Runtime management functions iterate the block array, filter invalid or wrong-type blocks, call optional function pointers, and return the last error seen.

## Dependencies
This file depends on `amdgpu.h` for `struct amdgpu_device`, device state, logging, and harvest masks, and `amdgpu_ip.h` for IP block types and structures. It relies on per-IP `amd_ip_funcs` callbacks supplied by individual IP implementations.

## Integration Points
KMS/device initialization uses the registration helpers to build the active IP list. Power management and reset paths use suspend/resume/status helpers. KMS user queries use `amdgpu_device_ip_get_ip_block()` to validate hardware presence. Logical instance mapping feeds user-visible and internal instance selection for multi-instance GC, SDMA, and video engines.

## Risks
The code assumes `num_ip_blocks` remains within the allocated array; overflow protection is not in this file. Logical instance conversion does not validate `inst` against `HWIP_MAX_INSTANCE` or mapped `-1` entries, so callers must pass valid logical instances. `ip_block_name()` only checks the upper bound and assumes non-negative enum values. Clock/powergating helpers continue after failures and return only the last error, which can hide earlier failures.

## Test/Build Signals
Build coverage should catch mismatched callback prototypes and enum additions missing from headers. Runtime signals include boot logs for detected IP blocks, suspend/resume failures, and clock/powergating error messages. Multi-instance ASIC tests should verify logical-to-physical mapping for sparse XCC, SDMA, and VCN masks.
