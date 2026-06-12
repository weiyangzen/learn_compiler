# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.h

## Purpose
This header exposes JPEG v4.0 sub-block identifiers for RAS poison checks and the JPEG v4.0 IP block descriptor.

## Important APIs/Data Structures
- `enum amdgpu_jpeg_v4_0_sub_block` defines `AMDGPU_JPEG_V4_0_JPEG0`, `AMDGPU_JPEG_V4_0_JPEG1`, and a max sentinel.
- `jpeg_v4_0_ip_block` is the exported IP descriptor for JPEG major 4 minor 0 revision 0.

## Control Flow
No runtime code exists in the header. The enum is consumed by poison-query loops in `jpeg_v4_0.c`, and the descriptor declaration is consumed by amdgpu IP discovery code.

## Dependencies
The descriptor declaration requires amdgpu IP block type definitions from surrounding includes. The enum maps to RAS status registers used by the companion implementation.

## Integration Points
The header is the narrow public contract between JPEG v4.0 implementation and the rest of amdgpu. RAS code in the `.c` file relies on the enum range to decide which JPEG sub-block status registers to inspect.

## Risks
The enum covers two JPEG sub-blocks. Hardware or firmware changes that alter sub-block layout require updates here and in the RAS switch statement.

## Test/Build Signals
Build success confirms the descriptor exists in `jpeg_v4_0.c`. Runtime RAS testing should show the poison query iterating over the declared sub-block range and reporting supported status bits.
