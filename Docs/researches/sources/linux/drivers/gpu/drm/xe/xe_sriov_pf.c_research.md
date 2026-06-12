# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf.c

## Purpose
Implements SR-IOV Physical Function readiness, early/late initialization, readiness waiting, guard-based lockdown, and PF summary reporting.

## Important APIs/Data Structures
- `xe_sriov_pf_readiness()` validates PF prerequisites and configures supported VF limits.
- `xe_sriov_pf_init_early()` allocates per-VF state, initializes master lock, migration, guard, service, and MERT early state.
- `xe_sriov_pf_init_late()` initializes GT PF state and sysfs.
- `xe_sriov_pf_wait_ready()` waits for all GT PF services.
- `xe_sriov_pf_lockdown()`/`end_lockdown()` use `xe_guard` to prevent VF enabling.
- `xe_sriov_pf_print_vfs_summary()` reports total/supported/enabled VFs.

## Control Flow
Readiness requires PCI PF status, GuC submission, and a nonzero configured VF limit; otherwise it reduces PCI total VFs to zero and continues native. Early init creates state sized for PF plus all supported VFs and initializes migration/service helpers. Late init iterates all GTs before sysfs setup. Lockdown arms a guard and must be disarmed by the matching release path.

## Dependencies
Depends on PCI SR-IOV, Xe configfs, GT PF modules, PF migration/service/sysfs, MERT, guard helpers, DRM managed allocation, and SR-IOV logging.

## Integration Points
Called by common SR-IOV init/probe and by debugfs/sysfs paths controlling VF enablement and reporting.

## Risks
Misconfigured max VFs can disable PF mode. Guard misuse can leave VF enabling locked down. Partial GT init failures abort late PF initialization.

## Test/Build Signals
Requires `CONFIG_PCI_IOV` and SR-IOV-capable hardware. Runtime signals include VF limit adjustment, PF readiness logs, sysfs/debugfs VF summaries, and successful GT PF readiness waits.
