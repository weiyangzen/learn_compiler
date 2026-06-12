# Research: sources/linux/drivers/scsi/scsi_scan.c

## Purpose

`scsi_scan.c` implements SCSI discovery. It allocates targets and devices, probes LUNs with INQUIRY and REPORT LUNS, applies device quirk flags, configures queues and transport data, publishes devices to sysfs, and supports synchronous, asynchronous, manual, and disabled scan modes.

## Important APIs/data structures

- Module parameters: `max_luns`, `scan`, and `inq_timeout`.
- Async scan state: `struct async_scan_data`, `scanning_hosts`, and `async_scan_lock`.
- Allocation/lifecycle helpers: `scsi_alloc_target()`, `scsi_target_reap()`, `scsi_alloc_sdev()`, `scsi_realloc_sdev_budget_map()`.
- Probe helpers: `scsi_probe_lun()`, `scsi_add_lun()`, `scsi_probe_and_add_lun()`, `scsi_sequential_lun_scan()`, and `scsi_report_lun_scan()`.
- Public APIs: `scsi_complete_async_scans()`, `scsi_scan_target()`, `scsi_scan_host_selected()`, `scsi_scan_host()`, `scsi_add_device()`, `__scsi_add_device()`, `scsi_rescan_device()`, `scsi_resume_device()`, `scsi_forget_host()`, and `scsi_get_pseudo_sdev()`.

## Control flow

Host scanning begins in `scsi_scan_host()` unless the `scan` parameter is `none` or `manual`. It takes a runtime PM reference, optionally prepares async state, then either schedules `do_scan_async()` or scans inline. The normal scan path calls `scsi_scan_host_selected()` across wildcard channels, IDs, and LUNs. Each target is allocated or reused, LUN 0 is probed first, and successful or target-present responses lead to REPORT LUNS scanning when supported, otherwise sequential LUN scanning.

LUN probing allocates a `scsi_device`, sends INQUIRY with retry handling for unit attention and timeouts, sanitizes inquiry strings, reads devinfo flags, and sets SCSI level and LUN-in-CDB behavior. `scsi_add_lun()` copies inquiry data into the device, derives vendor/model/rev/type/removable/tagging fields, applies BLIST quirks, configures transport and queue limits, calls low-level `sdev_configure`, attaches VPD and CDL data, and adds the device to sysfs for synchronous scans. Asynchronous scans defer sysfs publication until `scsi_finish_async_scan()` so device announcement order is controlled.

## Dependencies

The file depends on SCSI protocol constants, SCSI host/device/transport APIs, device handler hooks, block multiqueue and queue limits, sbitmap, async probing, runtime PM helpers from `scsi_pm.c`, sysfs publishing from `scsi_sysfs.c`, and logging macros from `scsi_logging.h`.

## Integration points

`scsi_proc.c` and `scsi_sysfs.c` invoke `scsi_scan_host_selected()` for manual scans. `scsi_sysfs.c` provides `scsi_sysfs_device_initialize()`, `scsi_sysfs_add_sdev()`, and `__scsi_remove_device()` used during allocation and error unwind. `scsi_pm.c` calls `scsi_complete_async_scans()` before host suspend. Low-level drivers integrate through `scsi_host_template` callbacks such as `target_alloc`, `target_destroy`, `sdev_init`, `sdev_configure`, `sdev_destroy`, `scan_start`, `scan_finished`, and queue depth hooks.

## Risks

Discovery has many race-sensitive lifetimes: target reap references, device references, async scan ordering, runtime PM references, and host scan mutexes must remain balanced. INQUIRY and REPORT LUNS behavior must tolerate broken devices, short responses, sparse LUNs, and quirk flags without hanging discovery. Queue budget map resizing interacts with queue depth and queue freezing. Manual and async scans must not expose partially initialized devices.

## Test/build signals

Useful build signals include configurations with async scan enabled and disabled, logging enabled, PM enabled, and device handlers enabled. Runtime signals include correct device enumeration, ordered async publication, functional manual scans, no leaks on failed INQUIRY or configuration, and KERN logs from `SCSI_LOG_SCAN_BUS` when scan logging is enabled.
