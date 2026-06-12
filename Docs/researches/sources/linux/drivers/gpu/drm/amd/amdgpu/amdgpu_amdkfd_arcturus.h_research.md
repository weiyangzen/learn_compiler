# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.h

## Purpose

This header declares the Arcturus SDMA HQD helper API used by Arcturus itself and by Aldebaran reuse code. It isolates SDMA queue operations from the broader GFX9 compute callback set.

## Important APIs/Data Structures

- `kgd_arcturus_hqd_sdma_load()` loads an SDMA MQD into hardware, optionally reading a user write pointer through a supplied `mm_struct`.
- `kgd_arcturus_hqd_sdma_dump()` returns a register dump for a given SDMA engine and queue.
- `kgd_arcturus_hqd_sdma_is_occupied()` checks whether a hardware SDMA HQD matches the queue described by an MQD.
- `kgd_arcturus_hqd_sdma_destroy()` requests SDMA queue destruction with a microsecond timeout.
- No data structures are defined here; the MQD is passed as `void *` and interpreted by the implementation.

## Control Flow

- The header has no runtime flow, but it defines the call sequence KFD uses through callback tables: load, optional dump/occupancy checks, and destroy.
- Implementations are called indirectly from `kfd2kgd_calls` tables, not usually by direct source-level calls.

## Dependencies

- Depends on `struct amdgpu_device`, `struct mm_struct`, `uint32_t`, and user-pointer annotations supplied through included context.
- Semantically depends on `v9_sdma_mqd` layout in the implementation even though the type is hidden behind `void *`.

## Integration Points

- Included by Aldebaran code to reuse Arcturus SDMA queue operations.
- Forms a small compatibility boundary between generation-specific callback tables and shared SDMA behavior.

## Risks

- The opaque `void *mqd` API gives no compile-time guarantee that callers pass an Arcturus/GFX9-compatible SDMA MQD.
- Timeout units and queue id/engine id meanings must match the implementation and KFD scheduler expectations.
- Prototype changes affect multiple hardware callback tables.

## Test/Build Signals

- Build signal: Arcturus and Aldebaran callback-table compilation catches signature mismatches.
- Runtime signal: SDMA queue load/destroy on Arcturus-family hardware validates the declared ABI.
