# Research: sources/linux/drivers/s390/block/dasd_alias.c

## Purpose

This file manages Parallel Access Volume alias devices for the DASD ECKD discipline. It organizes devices by storage server and logical control unit, maintains base/alias PAV groups, selects alias devices for I/O, refreshes unit address configuration, and handles summary unit check recovery across an LCU.

The file is intentionally centered around correctness for configuration changes and recovery. Its hot path is `dasd_alias_get_start_dev()`, which performs simple round-robin alias selection with a load check.

## Important APIs/Data Structures

- `struct alias_root aliastree`: global tree root containing the server list and a spinlock.
- `struct alias_server`: groups LCUs by vendor and serial.
- `struct alias_lcu`: per-LCU state, including UAC data, PAV mode, active/inactive device lists, PAV groups, work items, flags, and lock.
- `struct alias_pav_group`: groups one or more base devices with aliases for base PAV, or the single alias group for HyperPAV.
- `struct dasd_uid`: identity and unit-address information used to place devices into servers, LCUs, and groups.
- Main public functions: `dasd_alias_make_device_known_to_lcu()`, `dasd_alias_disconnect_device_from_lcu()`, `dasd_alias_add_device()`, `dasd_alias_update_add_device()`, `dasd_alias_remove_device()`, `dasd_alias_get_start_dev()`, and `dasd_alias_handle_summary_unit_check()`.

## Control Flow

Device discovery starts with `dasd_alias_make_device_known_to_lcu()`. It obtains the ECKD UID, finds or allocates the matching server and LCU, then places the device on the LCU inactive list and records the LCU in the device private area. Allocation is lock-aware: the code drops the global tree lock before memory allocation and rechecks after reacquiring it.

When a device is ready for service, `dasd_alias_add_device()` validates the current unit-address configuration. If the LCU update is pending or a UID type mismatch is detected, the device is kept active but ungrouped and `_schedule_lcu_update()` starts the delayed UAC worker. Otherwise `_add_device_to_lcu()` updates the device UID from UAC data and moves it into either the active list for `NO_PAV` or a PAV group base/alias list.

The UAC update path is handled by `lcu_update_work()`. `_lcu_update()` first dissolves existing PAV groups back into the active list, reads unit address configuration with a PSF/RSSD request, detects whether the LCU uses base PAV or HyperPAV, and re-adds active devices to the appropriate groups. Failed updates are retried later unless the suborder is unsupported.

I/O alias selection happens in `dasd_alias_get_start_dev()`. It rejects LCUs without PAV, with pending updates, or without prefix support. For a valid base device group, it rotates through aliases using `group->next`, then returns an alias only when the alias has lower outstanding count than the base, is not stopped, and is not offline.

Summary unit check handling starts in `dasd_alias_handle_summary_unit_check()`. It stops all devices on the LCU, marks configuration update flags, stores the summary reason, and schedules `summary_unit_check_handling_work()`. The worker flushes alias queues, resets the summary unit check with an RSCK command, unstops all devices, restarts base devices, and schedules a UAC refresh.

Device removal uses `dasd_alias_remove_device()` for service removal and `dasd_alias_disconnect_device_from_lcu()` for full teardown. Disconnect cancels workers that reference the device, removes it from LCU lists, frees empty LCUs and servers, and reschedules updates when needed.

## Dependencies

- ECKD-private state and commands from `dasd_eckd.h`, including UAC structures, UID fields, PSF/RSSD, RSCK, PAV type constants, and unit address constants.
- DASD core helpers from `dasd_int.h`: request allocation/freeing, sleep-on execution, device reference management, queue flushing, scheduling, stop bits, logging, and lock helpers.
- Linux list, workqueue, completion, spinlock, allocation, and EBCDIC conversion APIs.

## Integration Points

- ECKD device setup calls into `make_device_known`, `add_device`, `remove_device`, and `disconnect` at different lifecycle stages.
- ECKD I/O scheduling can call `dasd_alias_get_start_dev()` to choose an alias start device instead of the base device.
- ERP handling can remove aliases and reload devices when dynamic PAV mapping appears stale.
- Summary unit check work integrates with DASD queue stopping, alias queue flushing, RSCK execution, and base-device restart scheduling.
- The LCU update request path sends ECKD PSF/RSSD channel programs through the DASD core sleep-on interface.

## Risks

- The LCU lists are modified by discovery, removal, workqueues, summary recovery, and I/O selection. Lock ordering and worker cancellation are critical.
- `flush_all_alias_devices_on_lcu()` deliberately drops the LCU lock while flushing queues, then revalidates list membership; this is a high-risk concurrency area.
- UAC data can become stale due to summary unit checks or dynamic PAV changes. The code uses `NEED_UAC_UPDATE` and `UPDATE_PENDING` flags to prevent grouping against stale data.
- Device references must be paired around scheduled work. Missed `dasd_put_device()` calls would leak devices; early worker cancellation must release references.
- Alias selection intentionally returns `NULL` in many cases, falling back to base I/O. Regressions here can reduce performance or route I/O through an invalid alias.

## Test/Build Signals

- Build coverage requires ECKD DASD definitions for alias server, LCU, PAV groups, UAC data, and ECKD CCW commands.
- Runtime signals include DBF warnings for UAC update failures, UID type mismatches, prefix/PAV mismatches, and summary unit check scheduling.
- Test scenarios should cover base PAV, HyperPAV, no-PAV, device add/remove while update work is pending, summary unit check recovery, unsupported UAC suborder, and alias-device queue flushing.
- Correctness checks should verify that devices return to inactive lists on removal, empty LCUs/servers are freed, base devices are restarted after summary unit check handling, and alias selection never returns stopped or offline devices.
