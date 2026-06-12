# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration_types.h

## Purpose
Defines per-VF PF migration state stored at GT scope.

## Important APIs/data structures
`struct xe_gt_sriov_migration_data` contains a `ptr_ring` for queued migration packets and a nested `save` structure with `data_remaining` and `vram_offset`.

## Control flow
The PF migration implementation initializes the ring per VF, marks packet types in `data_remaining`, clears each type after successful save, and uses `vram_offset` to continue chunked VRAM saves across worker iterations.

## Dependencies
Depends on Linux `ptr_ring`. Packet lifetimes are managed by the implementation with `xe_sriov_packet_free`.

## Integration points
Embedded in `xe_gt_sriov_metadata.migration` for each VF and used by PF control during save/restore state transitions.

## Risks
`data_remaining` stores packet-type bits, so it assumes packet type values fit in an unsigned long bitset. `vram_offset` must be reset before each save or VRAM streams could skip data.

## Test/build signals
Migration init/cleanup should validate ring allocation and cleanup actions; repeated saves should confirm `vram_offset` resets.
