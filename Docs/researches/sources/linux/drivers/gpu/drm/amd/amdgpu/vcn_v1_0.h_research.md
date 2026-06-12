# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.h

## Purpose
This header exposes the VCN 1.0 IP block and two power-use helpers that are needed outside `vcn_v1_0.c`, notably by code that must coordinate VCN 1.0 and JPEG 1.0 use.

## Important APIs/data structures
- `vcn_v1_0_ring_end_use(struct amdgpu_ring *ring)` schedules delayed idle work and releases the VCN/JPEG workaround mutex.
- `vcn_v1_0_set_pg_for_begin_use(struct amdgpu_ring *ring, bool set_clocks)` ungates VCN as needed and sets DPG pause state before ring use.
- `vcn_v1_0_ip_block` is the exported IP block descriptor.

## Control flow
The header itself has no runtime control flow. It declares helper entry points whose implementation performs delayed-work, DPM, powergating, and DPG pause management.

## Dependencies
The declarations require AMDGPU ring and IP block types plus `bool`. The file does not include the defining headers, so callers must include it after the normal AMDGPU context headers.

## Integration points
The helper declarations allow JPEG or shared VCN paths to reuse VCN 1.0-specific power sequencing. The IP block declaration is consumed by hardware/IP registration code.

## Risks
The helper names expose low-level power sequencing; incorrect external use could bypass the matching mutex/delayed-work discipline in `vcn_v1_0_ring_begin_use`. Include-order dependence is also present because this header is declaration-only.

## Test/build signals
Compile success validates that consumers include the required AMDGPU types. Functional validation comes from VCN/JPEG submissions that call begin/end hooks, exercise DPG pause, and confirm the exported `vcn_v1_0_ip_block` is linked exactly once.
