# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_2.h

## Purpose
This header declares the VCN 5.0.2 IP block descriptor for AMDGPU IP registration. It is intentionally minimal.

## Important APIs/Data Structures
The sole public API is `extern const struct amdgpu_ip_block_version vcn_v5_0_2_ip_block`.

## Control Flow
There is no executable control flow. The header only guards and exposes an extern symbol.

## Dependencies
Including files must already have the AMDGPU IP block type definition in scope. There are no local register constants or enums in this header.

## Integration Points
AMDGPU IP registration code can reference `vcn_v5_0_2_ip_block`. The matching implementation includes this header to keep the exported symbol declaration consistent.

## Risks
Because the header carries no revision-specific constants, all hardware-specific values are embedded in the C implementation or sibling headers. The include guard uses lowercase `v`, matching the file but differing from some uppercase sibling guards.

## Test/Build Signals
The relevant build signal is successful linkage against `vcn_v5_0_2_ip_block` from `vcn_v5_0_2.c`; runtime validation happens through the implementation's IP block lifecycle.
