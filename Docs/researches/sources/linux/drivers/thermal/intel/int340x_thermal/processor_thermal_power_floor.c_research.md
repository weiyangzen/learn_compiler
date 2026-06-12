# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_power_floor.c

## Purpose
This module exposes and processes processor thermal power-floor notifications. Power floor indicates the hardware has reduced power to a minimum possible level and can notify user space through the processor thermal PCI device.

## Important APIs/Data Structures
Status is read from `SOC_WT_RES_INT_STATUS_OFFSET`, with status bit 39 and interrupt-active bit 3. Exported APIs include `proc_thermal_read_power_floor_status()`, set/get state helpers, `proc_thermal_check_power_floor_intr()`, and `proc_thermal_power_floor_intr_callback()`. A global `enable_state` and `pf_lock` track mailbox interrupt enablement.

## Control Flow
The sysfs store path in `processor_thermal_device.c` calls `proc_thermal_power_floor_set_state()`, which uses the mailbox interrupt config helper to enable or disable bit 31. The hard IRQ path calls `proc_thermal_check_power_floor_intr()` to decide if threaded processing is needed. The threaded callback checks the active bit and calls `sysfs_notify()` for `power_limits/power_floor_status`.

## Dependencies
It depends on processor thermal MMIO state, the mailbox helper, PCI sysfs objects, and `processor_thermal_device.h` definitions.

## Integration Points
This feature is selected by `PROC_THERMAL_FEATURE_POWER_FLOOR` in newer processor PCI ID feature masks. Its user-facing attributes live in the shared `power_limits` sysfs group.

## Risks
Enable state is static and global, not per device. The callback only notifies user space; status must be reread through sysfs. Interrupt status clearing is handled by the PCI driver, so ordering with other users of the shared status register matters.

## Test/Build Signals
Runtime signals include visible `power_floor_status` and `power_floor_enable` attributes when the feature flag is present, mailbox writes on enable changes, and sysfs notifications after active power-floor interrupts.
