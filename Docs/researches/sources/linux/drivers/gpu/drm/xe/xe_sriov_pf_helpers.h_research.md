# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_helpers.h

## Purpose
Provides small PF helper APIs for VF id validation, VF count access, admin-only mode, master lock access, and guard arm/disarm declarations.

## Important APIs/Data Structures
- `xe_sriov_pf_assert_vfid()` validates a VFID in debug builds.
- `xe_sriov_pf_get_totalvfs()` returns the driver-supported VF limit.
- `xe_sriov_pf_num_vfs()` returns currently enabled VFs from PCI.
- `xe_sriov_pf_admin_only()` reports admin-only PF mode.
- `xe_sriov_pf_master_mutex()` returns the PF master mutex.
- `xe_sriov_pf_arm_guard()` and `xe_sriov_pf_disarm_guard()` coordinate guard ownership.

## Control Flow
Inline helpers assert PF mode and then read PF fields or PCI state. Guard functions are implemented in `xe_sriov_pf.c`.

## Dependencies
Includes Xe assert, device types, SR-IOV common helpers, and SR-IOV types.

## Integration Points
Used by packet, migration, PF control, debugfs, provisioning, and other PF-only code.

## Risks
Helpers assume the caller is on a PF and that PF early initialization populated `xe->sriov.pf` fields. VFID zero represents PF in some contexts and must be handled intentionally.

## Test/Build Signals
Compiler coverage validates inline use; runtime assertions catch invalid mode/VFID usage in debug builds.
