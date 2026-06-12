# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_migration.h

## Purpose
Declares device-level SR-IOV PF migration APIs.

## Important APIs/Data Structures
- Initialization/support: `xe_sriov_pf_migration_init()`, `xe_sriov_pf_migration_supported()`, `xe_sriov_pf_migration_disable()`.
- Data flow: `xe_sriov_pf_migration_save_consume()`, `xe_sriov_pf_migration_restore_produce()`, `xe_sriov_pf_migration_read()`, `xe_sriov_pf_migration_write()`.
- Utility: `xe_sriov_pf_migration_size()` and `xe_sriov_pf_migration_waitqueue()`.

## Control Flow
No implementation is present; PF init/control/debugfs and GT migration code call the declared functions.

## Dependencies
Includes Linux types and waitqueue definitions; forward-declares Xe device and packet.

## Integration Points
Used by PF init, PF control save/restore, packet streaming, debugfs migration files, and GT migration producers.

## Risks
Callers must operate on PF devices and valid VFIDs, and must coordinate stream access with the per-VF migration lock where required.

## Test/Build Signals
Compiler checks declaration consistency; runtime coverage comes from SR-IOV migration debugfs operations.
