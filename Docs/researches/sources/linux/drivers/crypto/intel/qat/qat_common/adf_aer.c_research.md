# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_aer.c

## Purpose
This file implements PCI error recovery and software-triggered reset orchestration. It translates PCI AER events into QAT device restart flow, schedules restart work on dedicated workqueues, coordinates SR-IOV re-enable after restart, and exports the `pci_error_handlers` used by PF drivers.

## Important APIs/Data Structures
Important structures are `adf_reset_dev_data`, `adf_sriov_dev_data`, and `adf_fatal_error_data`. Key APIs are `adf_error_detected()`, `adf_slot_reset()`, `adf_dev_restore()`, `adf_dev_aer_schedule_reset()`, `adf_notify_fatal_error()`, `adf_reset_sbr()`, `adf_reset_flr()`, and the exported `adf_err_handler`.

## Control Flow
On error detection the file marks the device restarting, stops request processing and the device, and asks PCI for reset. Restart work later runs `adf_dev_restart()`, re-enables SR-IOV, notifies VFs and services, and clears the restarting bit. The slot-reset path covers PCI-managed recovery and restarts the device with `adf_dev_up(accel_dev, false)`.

## Dependencies
It depends on common lifecycle helpers, service notification, PF/VF notification, and the family-provided reset and optional arbitration callbacks stored in `adf_hw_device_data`.

## Integration Points
It is the common recovery backend for every PF driver that assigns `adf_err_handler`, and it is also reused by internal fatal-error notification paths.

## Risks
The main risks are ordering and concurrency. Reset touches services, VFs, PCI state, SR-IOV, and hardware callbacks at once, so a small sequencing error can leave software state inconsistent with the device.

## Test/Build Signals
Signals are AER logs, reset-worker completion or timeout, and restart notifications. There are no unit tests in the file.
