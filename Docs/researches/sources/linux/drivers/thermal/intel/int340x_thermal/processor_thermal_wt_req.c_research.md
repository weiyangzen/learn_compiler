# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_req.c

## Purpose
This module exposes a user-controlled workload type request interface through processor thermal mailbox commands. It lets user space advertise coarse workload classes to firmware.

## Important APIs/Data Structures
`workload_types[]` defines the user-visible strings: `none`, `idle`, `semi_active`, `bursty`, `sustained`, and `battery_life`. The sysfs group `workload_request` contains `workload_available_types` and read/write `workload_type`. Mailbox commands are `MBOX_CMD_WORKLOAD_TYPE_READ` and `MBOX_CMD_WORKLOAD_TYPE_WRITE`.

## Control Flow
`proc_thermal_wt_req_add()` first probes mailbox support with a workload-type read; if the command fails, setup returns success without creating sysfs. Writes parse a workload string, convert it to an index, set valid and AC/DC bits for nonzero values, and send the mailbox write. Reads fetch the mailbox value, mask to the low byte, validate the index, and print the matching string.

## Dependencies
The file depends on processor thermal mailbox helpers, PCI device driver data, and sysfs attribute groups.

## Integration Points
`proc_thermal_mmio_add()` prefers this request interface when `PROC_THERMAL_FEATURE_WT_REQ` is set; otherwise it may choose workload hints. The user-facing ABI is under the processor thermal PCI device.

## Risks
Mailbox failure during add is treated as feature absence, not a driver error. Store/show return `false` for mailbox errors in two paths, which maps to zero rather than a negative errno. Workload string parsing truncates at 14 characters by design.

## Test/Build Signals
Runtime signals include creation of `workload_request` only when mailbox read succeeds, available types printed in order, writes producing mailbox commands with valid bits, and reads returning one listed workload type.
