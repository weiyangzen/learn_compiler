# Research: sources/linux/drivers/usb/storage/uas.c

## Purpose
This file implements the USB Attached SCSI driver, a separate high-throughput path from classic usb-storage. It manages UAS command tags, USB streams, command/status/data URBs, SCSI host integration, error handling, reset, suspend/resume, disconnect, and module registration.

## Important APIs/Data Structures
- `struct uas_dev_info` stores the USB interface/device, URB anchors, quirk flags, queue depth, endpoint pipes, stream use, command table, work items, and lock.
- `struct uas_cmd_info` is per-command private data with state bits, UAS tag, and command/data URB pointers.
- State bits such as `SUBMIT_STATUS_URB`, `ALLOC_DATA_IN_URB`, `COMMAND_INFLIGHT`, `DATA_IN_URB_INFLIGHT`, and `COMMAND_ABORTED` drive staged submission and completion.
- SCSI host template `uas_host_template` provides `queuecommand`, target/device setup, abort, and host reset handlers.
- USB driver `uas_driver` binds through `uas_usb_ids`, including `unusual_uas.h` entries and generic UAS/mass-storage interface IDs.

## Control Flow
Probe checks `uas_use_uas_driver()`, switches to the UAS altsetting, allocates a SCSI host, configures endpoints/streams, sets queue depth, adds the host, and schedules scan work. Each SCSI command gets a free UAS tag, allocates/submits status, data, and command URBs, and may be retried through a private workqueue when atomic allocation or submission cannot complete immediately. Status URB completions process STATUS, READ_READY, WRITE_READY, and RESPONSE IUs; data completions update residuals; completion occurs only when command and data inflight bits are clear. Error handling kills anchored URBs, zaps pending commands, and resets the USB device.

## Dependencies
- Uses USB core APIs for alternate settings, endpoints, streams, URB anchors, and reset.
- Uses SCSI core APIs for queueing, command private data, device configuration, queue depth, host reset, and scan.
- Includes `uas-detect.h` for binding decisions and `scsiglue.h` for shared sense data such as `usb_stor_sense_invalidCDB`.
- Uses quirk flags from `<linux/usb_usual.h>` and entries expanded from `unusual_uas.h`.

## Integration Points
- Competes/cooperates with `usb-storage`: `usb.c` declines devices that `uas_use_uas_driver()` accepts, while `uas.c` declines devices that helper rejects.
- `unusual_uas.h` supplies device-specific flags for UAS behavior and fallback.
- Type of USB host controller matters: streams and scatter-gather capability gate UAS use.
- SCSI device configuration translates USB quirks into block/SCSI limits such as max sectors, no REPORT OPCODES, broken FUA, and capacity heuristics.

## Risks
- Command state transitions are lock-sensitive; incorrect bit updates can leak URBs, double-complete commands, or leave commands stuck.
- Abort handler intentionally returns `FAILED` after dropping references, relying on host reset for recovery.
- Stream allocation/freeing must match reset, disconnect, and shutdown paths.
- Pending work and URB anchors must be flushed without memory-reclaim deadlocks, hence the private `WQ_MEM_RECLAIM` workqueue.
- Falling back to usb-storage depends on accurate UAS detection and quirks.

## Test/Build Signals
- Build should compile with `CONFIG_USB_UAS` and export the USB device ID table.
- Runtime validation includes UAS binding, queue depth/tag use, read/write readiness sequencing, command errors with sense data, abort followed by host reset, suspend/reset_resume, disconnect during I/O, and reboot shutdown reverting to usb-storage mode.
