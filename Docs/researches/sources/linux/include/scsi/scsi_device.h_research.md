# Research: sources/linux/include/scsi/scsi_device.h

## Purpose
`scsi_device.h` defines `struct scsi_device`, `struct scsi_target`, their state models, event types, VPD storage, device-management APIs, and helpers for scanning, quiescing, executing internal commands, and accessing device capabilities.

## Important APIs/Data Structures
- `enum scsi_device_state`, `enum scsi_scan_mode`, and `enum scsi_device_event` model device lifecycle and asynchronous events.
- `struct scsi_vpd` stores RCU-managed VPD page data.
- `struct scsi_device` contains host/queue linkage, queue-depth throttling, inquiry/VPD data, blacklist flags, power-management policy, feature quirks, event work, statistics, sysfs devices, handler data, SG settings, and transport-private tail storage.
- `struct scsi_target` groups devices by channel/id and tracks target-level blocking, single-LUN policy, state, and transport-private tail storage.
- APIs cover add/remove/lookup, queue-depth changes, mode sense/select, test unit ready, VPD pages, opcode reports, state changes, event dispatch, quiesce/resume, target scan/removal, `scsi_execute_cmd()`, internal commands, and VPD string extraction.
- Inline helpers expose online/blocked/created checks, protocol features, VPD support, busy count, pseudo-device detection, and module aliasing.

## Control Flow
Scanning creates targets and devices, performs inquiry, applies devinfo quirks, configures queue limits, attaches VPD, and transitions devices to running or offline states. I/O paths consult state and queue-depth counters. Events are queued to device work. Utility commands use `scsi_execute_cmd()` with optional sense and retry matching. Removal transitions through cancel/delete states and reaps targets.

## Dependencies
The header depends on lists, spinlocks, workqueues, block-mq, sbitmap, atomics, and core SCSI constants. It also references device handlers, request queues, and Linux device model structures.

## Integration Points
This is the key object shared by SCSI upper-level drivers, low-level drivers, transport classes, device handlers, SG/BSG, scanning code, and EH. Transport headers reserve and access tail storage through `sdev_data` and `starget_data`.

## Risks
The state machine must remain synchronized with sysfs descriptions and enforcement code. Device and target iteration has strict reference/locking requirements. Many bitfields encode quirk policy from inquiry/devinfo; incorrect settings can disable commands or issue unsafe ones. VPD pointers are RCU-managed and require proper lifetime handling.

## Test/Build Signals
Build signals include any SCSI driver or upper-level driver compilation. Runtime signals include scanning/rescanning, state transitions, queue-depth ramping after QUEUE_FULL, VPD attachment, event delivery, device handler activation, internal command retries, and PM get/put behavior.
