# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v3_1.h

## Purpose
This header publishes the UVD 3.1 AMDGPU IP block descriptor to the rest of the driver. It is intentionally minimal and contains only include guards plus the external declaration needed by ASIC/IP discovery code.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version uvd_v3_1_ip_block;` is the sole API. The definition lives in `uvd_v3_1.c` and identifies UVD major 3, minor 1.
- The include guard `__UVD_V3_1_H__` prevents duplicate declaration.

## Control Flow
There is no executable control flow. Compile-time inclusion makes the `uvd_v3_1_ip_block` symbol visible wherever UVD 3.1 support is selected.

## Dependencies
The declaration assumes `struct amdgpu_ip_block_version` is already visible from surrounding AMDGPU headers. This header itself does not include those definitions.

## Integration Points
ASIC setup tables or switch logic can include this header and reference `uvd_v3_1_ip_block` without knowing the implementation details in `uvd_v3_1.c`.

## Risks
- The header relies on include order for the structure definition.
- A mismatch between this declaration and the C definition would break linking or IP discovery.
- Because it exports only one symbol, any additional UVD 3.1 entry points must be deliberately added rather than hidden here.

## Test and Build Signals
Successful build/link verifies that exactly one compatible `uvd_v3_1_ip_block` definition is present. There are no runtime tests for the header alone; runtime validation comes through the UVD 3.1 IP block lifecycle.
