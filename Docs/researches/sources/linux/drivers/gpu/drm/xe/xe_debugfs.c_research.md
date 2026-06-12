# Research: sources/linux/drivers/gpu/drm/xe/xe_debugfs.c

## Purpose
`xe_debugfs.c` registers diagnostic and debug-control files for an Xe DRM device. It exposes static device info, SR-IOV info, workaround info, residency counters, forcewake holding, wedged-mode control, SVM timing knobs, late-binding disablement, fault injection, TTM managers, and per-tile/per-GT debugfs trees.

## Important APIs/Data Structures
- `debugfs_list` contains `info`, `sriov_info`, and `workarounds` seq-file entries.
- `debugfs_residencies` exposes Battlemage package and PCIe residency telemetry.
- `forcewake_all_fops` holds forcewake and runtime PM while the file is open.
- `wedged_mode_fops` reads/writes `xe->wedged.mode` and updates GuC scheduler reset policy when needed.
- Other file ops expose `page_reclaim_hw_assist`, `atomic_svm_timeslice_ms`, `min_run_period_lr_ms`, `min_run_period_pf_ms`, and `disable_late_binding`.
- `xe_debugfs_register()` is the public registration point.

## Control Flow
Probe calls `xe_debugfs_register()` after DRM registration. The function creates generic DRM info files, optional BMG residency files and fault injection, forcewake and wedged controls, timing knobs, page reclaim control if supported, TTM manager debugfs, tile/GT debugfs subtrees, PXP/PSMI debugfs, and SR-IOV PF/VF-specific entries.

## Dependencies
The file depends on Linux debugfs/fault injection, DRM debugfs helpers, Xe PM runtime, forcewake, GT/tile debugfs, GuC ADS policy, MMIO telemetry, PXP, PSMI, SR-IOV, workaround dumping, TTM resource managers, and optional debug-only BO/VM/migrate headers.

## Integration Points
`xe_device.c` invokes registration. Debug users interact through `/sys/kernel/debug/dri/...`. The wedged-mode entry integrates with device wedging policy in `xe_device.c`; forcewake files affect GT power domains.

## Risks
Debugfs writes can alter live scheduling/recovery policy and timing knobs. `forcewake_open()` must correctly unwind partial forcewake acquisition and runtime PM. Residency reads require runtime PM and telemetry access. These files are debug-only but can still destabilize a device if misused.

## Test/Build Signals
Build should cover `CONFIG_DEBUG_FS` and `CONFIG_DRM_XE_DEBUG`. Runtime tests can verify file creation, basic read/write parsing, forcewake open/release balance, wedged-mode policy updates, and BMG-only residency visibility.
