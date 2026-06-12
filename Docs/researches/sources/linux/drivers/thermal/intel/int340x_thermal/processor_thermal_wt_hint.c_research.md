# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_hint.c

## Purpose
This module exposes firmware-predicted workload type hints to user space. It allows user space to enable fast and, on some devices, slow workload prediction interrupts and read the predicted workload index.

## Important APIs/Data Structures
The workload type field is bits 47:40 of `SOC_WT_RES_INT_STATUS_OFFSET`; active interrupt bit is bit 2. Sysfs attributes are grouped under `workload_hint`: `workload_type_index`, `workload_hint_enable`, `workload_slow_hint_enable`, and `notification_delay_ms`. Exported callbacks handle interrupt checks and sysfs notifications.

## Control Flow
Enable stores parse boolean state and call `processor_thermal_mbox_interrupt_config()` with the selected enable bit and notification delay. `notification_delay_ms` rounds user input up to a power of two, programs the mailbox time-window encoding if hints are enabled, and saves the effective delay. The hard IRQ path calls `proc_thermal_check_wt_intr()`; the threaded path calls `proc_thermal_wt_intr_callback()` to notify `workload_type_index` when active.

## Dependencies
The module depends on processor thermal MMIO, mailbox configuration, PCI IDs for visibility filtering, and sysfs.

## Integration Points
`proc_thermal_mmio_add()` selects this module when `PROC_THERMAL_FEATURE_WT_HINT` is present and `WT_REQ` is absent. The newer processor PCI interrupt handler integrates its hard and threaded callbacks.

## Risks
Enable state and created-state variables are global. Slow hint enable is hidden for selected devices but otherwise shares the same status register. Removing the feature only disables the fast hint path, so slow hint state needs careful review if enabled.

## Test/Build Signals
Runtime signals include a `workload_hint` sysfs group, valid `-ENODATA` from `workload_type_index` when disabled, mailbox programming on enable and delay changes, and sysfs notifications on workload prediction interrupts.
