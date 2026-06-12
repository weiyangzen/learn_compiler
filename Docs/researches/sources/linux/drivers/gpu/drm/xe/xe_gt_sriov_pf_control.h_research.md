# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_control.h

## Purpose
Declares the PF GT SR-IOV control API used by the rest of the driver to initialize control state, restart after GT reset, drive VF lifecycle operations, coordinate migration save/restore, and consume GuC-to-PF state notifications.

## Important APIs/data structures
The header exposes lifecycle APIs (`init`, `restart`), VF commands (`pause_vf`, `resume_vf`, `stop_vf`), FLR APIs (`prepare_flr`, `trigger_flr`, `sync_flr`, `wait_flr`), and migration sequencing APIs for save and restore. It forward-declares `struct xe_gt` and uses standard Linux `errno` values.

## Control flow
Callers invoke the high-level operation matching their lifecycle event. Save/restore callers use a split protocol: trigger, repeatedly process or check data state, then finish. GuC notification dispatchers call `process_guc2pf` when PCI IOV support is enabled.

## Dependencies
Depends only on Linux type/error headers at compile time, but its implementation depends on GuC CT, SR-IOV PF config, migration, service, and monitor modules.

## Integration points
Used by PF debugfs control files, PF migration userspace plumbing, SR-IOV core FLR orchestration, and GuC event routing.

## Risks
The APIs encode implicit state preconditions, for example save/restore require a paused VF and resume rejects active save/restore. Misordered callers receive `-EPERM`, `-EBUSY`, `-EALREADY`, `-EIO`, or timeout errors from the implementation.

## Test/build signals
When `CONFIG_PCI_IOV` is disabled, `process_guc2pf` compiles to `-EPROTO`; other declarations remain available for PF builds that include the implementation.
