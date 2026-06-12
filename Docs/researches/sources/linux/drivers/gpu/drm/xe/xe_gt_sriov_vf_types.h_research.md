# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_vf_types.h

## Purpose
Defines GT-level VF SR-IOV state for negotiated versions, assigned resources, runtime register snapshots, and migration recovery.

## Important APIs/data structures
`xe_gt_sriov_vf_selfconfig` stores context and doorbell counts. `xe_gt_sriov_vf_runtime` stores GMDID, scheduler group status, and an array of offset/value runtime registers. `xe_gt_sriov_vf_migration` stores worker, lock, wait queue, scratch buffer, fixup counters, debug stoppers, marker, and recovery flags. `xe_gt_sriov_vf` aggregates these with GuC ABI versions.

## Control flow
VF query paths populate self config and runtime data. Migration event handling toggles recovery flags, queues the worker, waits for valid GGTT, and increments fixup completion count after successful fixups.

## Dependencies
Depends on Linux wait queues/workqueues/types and `xe_uc_fw_types.h`.

## Integration points
Embedded in GT SR-IOV state for VF devices and consumed by VF control, debugfs, migration-aware submit, and MMIO paths.

## Risks
Recovery flags require careful locking and memory barriers as implemented in the VF code. Runtime register arrays are searched with `bsearch`, so they must remain sorted by offset as provided by the PF.

## Test/build signals
Migration recovery tests should watch flag transitions, wait queue wakeups, and fixup counters. Runtime query tests should validate register lookup behavior.
