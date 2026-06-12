# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.c

## Purpose
Implements PF-side GT migration data production and consumption for VF save/restore. It serializes GuC state, GGTT config, MMIO software flags, and VRAM chunks into SR-IOV packets and routes restore packets back to the relevant subsystem.

## Important APIs/data structures
Public APIs include per-type save/restore helpers, `xe_gt_sriov_pf_migration_size`, ring status/free helpers, save pending/complete helpers, save/restore produce/consume helpers, and `init`. Core state is `xe_gt_sriov_migration_data`, especially a `ptr_ring`, `save.data_remaining`, and `save.vram_offset`.

## Control flow
Save initialization marks required packet types. The PF control worker invokes save helpers in GuC, GGTT, MMIO, VRAM order, producing packets into a bounded ring. Userspace consumes save packets. Restore reverses direction: userspace produces packets, the control worker consumes and dispatches them by packet type.

## Dependencies
Depends on GuC CT save/restore actions, GuC scratch buffers, packet allocation, PF config GGTT/LMEM helpers, MMIO VF views, BO locking/migration, DMA fences, and SR-IOV migration wait queues.

## Integration points
PF control calls this module for save/restore state-machine work. Userspace migration paths interact via the ring produce/consume APIs. Firmware version gating disables migration below GuC 70.54.0.

## Risks
The ring size is only five packets, so wakeups and backpressure must be correct. VRAM save is chunked at 512 MiB and waits on DMA fences with a 5 second timeout. Packet size/type validation is critical for restore safety.

## Test/build signals
Exercise with migration-supported and unsupported GuC versions, main/media GTs, DGFX LMEM, ring-full/ring-empty paths, and interrupted wait queues.
