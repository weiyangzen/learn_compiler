# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_ccs_mode.c

## Purpose
`xe_gt_ccs_mode.c` manages compute-slice-to-compute-engine partitioning through the `CCS_MODE` register and exposes per-GT sysfs controls for changing the number of user-visible compute engines.

## Important APIs and Data Structures
The exported functions are `xe_gt_apply_ccs_mode` and `xe_gt_ccs_mode_sysfs_init`. The sysfs attributes are `ccs_mode` and `num_cslices`. Important state includes `gt->ccs_mode`, `CCS_INSTANCES(gt)`, compute `struct xe_hw_engine` instances, and the `CCS_MODE` register fields.

## Control Flow
`__xe_gt_apply_ccs_mode` validates that the requested engine count divides available compute slices, builds a disabled-by-default mode value, iterates compute engines, assigns fused-in slices to logical engines, writes masked `CCS_MODE`, and logs the result. The sysfs store path parses a requested engine count, rejects invalid divisors or active DRM clients, optionally locks down SR-IOV PF when leaving the default mode, updates `gt->ccs_mode`, recalculates user engines, takes runtime PM, and triggers a GT reset so software and hardware agree.

## Dependencies
The file depends on GT engine masks, MMIO register definitions, Xe assertions, GT sysfs helpers, runtime PM, SR-IOV detection, PF lockdown helpers, and GT reset/user-engine APIs.

## Integration Points
`xe_gt.c` initializes the sysfs files after early engine init and applies default mode after uC load. GT restart reapplies CCS mode after reset. Userspace interacts through `<gt>/ccs_mode` and `<gt>/num_cslices`.

## Risks
Changing compute mode while DRM clients exist is rejected to avoid changing userspace-visible engine topology underneath clients. SR-IOV PF mode changes must coordinate with VF enablement through lockdown. Incorrect slice assignment can expose fused-off slices or route workloads to the wrong CCS instance. VF paths skip the feature.

## Test and Build Signals
Runtime signals include correct sysfs file creation only when multiple compute engines exist, `num_cslices` matching fused-in slices, valid `ccs_mode` writes triggering reset, invalid values returning `-EINVAL`, active clients returning `-EBUSY`, and `CCS_MODE` readback/debug logs matching expected partitioning.
