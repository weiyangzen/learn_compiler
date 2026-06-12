# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.h

## Purpose
This header exposes the JPEG v2.5 and v2.6 IP block descriptors and defines the v2.6 RAS sub-block identifiers used for poison status queries.

## Important APIs/Data Structures
- `enum amdgpu_jpeg_v2_6_sub_block` names `AMDGPU_JPEG_V2_6_JPEG0`, `AMDGPU_JPEG_V2_6_JPEG1`, and the max sentinel.
- `jpeg_v2_5_ip_block` and `jpeg_v2_6_ip_block` are the exported `struct amdgpu_ip_block_version` descriptors.

## Control Flow
The header has no runtime logic. The enum values drive switch statements in the v2.6 RAS poison-query path, while the exported IP block descriptors allow ASIC code to select the shared v2.5/v2.6 implementation.

## Dependencies
It depends on amdgpu core type declarations for `struct amdgpu_ip_block_version`. The enum values correspond to hardware RAS status registers read by the companion `.c` file.

## Integration Points
The IP descriptors integrate with amdgpu IP discovery. The enum integrates with `jpeg_v2_6_query_poison_by_instance()` and `jpeg_v2_6_query_ras_poison_status()` in `jpeg_v2_5.c`.

## Risks
The header only models two v2.6 sub-blocks. If hardware exposes additional JPEG RAS sub-blocks, both the enum and query implementation need coordinated updates.

## Test/Build Signals
Build success confirms descriptor definitions exist in the companion implementation. Runtime RAS poison checks should iterate through the enum range and report poison only for the supported sub-blocks.
