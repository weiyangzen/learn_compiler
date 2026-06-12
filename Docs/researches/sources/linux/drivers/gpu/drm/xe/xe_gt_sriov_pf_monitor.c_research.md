# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_monitor.c

## Purpose
Tracks GuC-reported adverse threshold events per VF at GT scope and resets those counters during VF FLR.

## Important APIs/data structures
Exports `xe_gt_sriov_pf_monitor_flr`, `xe_gt_sriov_pf_monitor_process_guc2pf`, and `xe_gt_sriov_pf_monitor_print_events`. Counters are stored in `gt->sriov.pf.vfs[vfid].monitor.guc.events[]`, indexed by GuC KLV threshold index.

## Control flow
GuC event messages are validated for origin/type/action/length, VFID is checked against total VFs, the threshold key is mapped to an index, and the corresponding counter is incremented. Printing skips VFs with no events unless SR-IOV debug mode is enabled.

## Dependencies
Depends on GuC SR-IOV adverse event ABI, KLV threshold helpers, PF config threshold getters, PF helper VFID validation, and SR-IOV printk helpers.

## Integration points
PF control invokes `monitor_flr` as part of FLR reset-data cleanup. PF debugfs exposes `adverse_events` through `xe_gt_sriov_pf_monitor_print_events`.

## Risks
Unknown threshold keys return `-ENOTCONN`, so firmware/key table drift must be visible. Counters are simple unsigned integers and are not protected by explicit locking.

## Test/build signals
`process_guc2pf` is stubbed to `-EPROTO` without `CONFIG_PCI_IOV`. Runtime tests should inject valid and invalid adverse event messages and confirm debugfs output.
