# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_migration.c

## Purpose
Implements device-level SR-IOV PF VF migration support: feature gating, per-VF migration state initialization, save data consumption, restore data production, stream read/write, and migration size aggregation.

## Important APIs/Data Structures
- `xe_sriov_pf_migration_init()` initializes per-VF locks, waitqueues, and cleanup actions.
- `xe_sriov_pf_migration_supported()` and `xe_sriov_pf_migration_disable()` gate migration support.
- `xe_sriov_pf_migration_save_consume()` waits for and consumes GT-produced save packets.
- `xe_sriov_pf_migration_restore_produce()` routes descriptor/trailer/data packets during restore.
- `xe_sriov_pf_migration_read()` and `write()` stream packets to/from userspace.
- `xe_sriov_pf_migration_size()` sums GT migration sizes.

## Control Flow
Initialization disables migration if memory-based IRQ support is missing, unless debug config keeps it available for development. Save consumption polls each GT, waits on a per-VF waitqueue when producers report `-EAGAIN`, and returns NULL at end of stream. Restore production handles descriptor compatibility and trailer completion specially, then routes data packets to the addressed GT. Read/write functions hold the per-VF migration mutex and loop over packet single-read/write helpers until the user buffer is consumed or no data remains.

## Dependencies
Depends on PF helpers, packet streaming, GT PF control/migration helpers, runtime PM users through debugfs callers, waitqueues, DRM managed cleanup, and SR-IOV logging.

## Integration Points
Used by PF debugfs `migration_data` and `migration_size`, PF control save/restore flows, and GT migration producers/consumers.

## Risks
Migration requires correct packet ordering: descriptor first, data packets, trailer last. Waitqueue wakeups must be driven by GT producers. Unsupported platforms disable migration outside debug builds. Malformed packet tile/GT/type fields are rejected.

## Test/Build Signals
Runtime validation includes full save/read and write/restore cycles, descriptor mismatch tests, wait-interrupt handling, and migration size reporting across all GTs.
