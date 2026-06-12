# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vf.c

## Purpose
Implements VF-side SR-IOV initialization, migration capability gating, migration disable logging, and VF debugfs registration.

## Important APIs/Data Structures
Exports `xe_sriov_vf_init_early()`, `xe_sriov_vf_init_late()`, `xe_sriov_vf_migration_supported()`, `xe_sriov_vf_migration_disable()`, and `xe_sriov_vf_debugfs_register()`. It updates `xe->sriov.vf.migration.disabled` and exposes `sa_info_vf_ccs` debugfs output.

## Control Flow
Early init disables migration if memory-based IRQ support is absent. Late init checks VF migration support, verifies GuC ABI at least 1.27.0, and initializes VF CCS migration support. Debugfs registration adds CCS diagnostic output for VF mode.

## Dependencies
Depends on VF GT GuC version queries, GuC version macros, memory IRQ capability, VF CCS helpers, SR-IOV logging, DRM debugfs, and managed DRM/device state.

## Integration Points
Called from VF device initialization and debugfs setup. The long in-file documentation connects this VF code to PF/VF migration restore and post-migration resource fixup flows.

## Risks
Migration may be silently disabled after logging when prerequisites are missing, so callers must use `xe_sriov_vf_migration_supported()` rather than assuming VF migration is available. GuC ABI gating and CCS initialization must stay aligned with firmware behavior.

## Test/Build Signals
Test VF boots with and without memirq, GuC ABI below and above 1.27.0, flat-CCS and non-flat-CCS platforms, and debugfs `sa_info_vf_ccs` output.
