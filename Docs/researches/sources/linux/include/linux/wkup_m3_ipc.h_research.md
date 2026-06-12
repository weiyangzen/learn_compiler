# Research: sources/linux/include/linux/wkup_m3_ipc.h

## Purpose
This header defines the TI Wakeup M3 IPC interface used by AMx3 SoC power-management code. It describes low-power states, IPC object state, wake source records, voltage-scaling firmware data headers, operation callbacks, and public get/put/control APIs.

## Important APIs/data structures
- State constants include `WKUP_M3_DEEPSLEEP`, `WKUP_M3_STANDBY`, and `WKUP_M3_IDLE`.
- `struct wkup_m3_ipc` holds remoteproc, IPC memory base, device, memory/resume/power configuration, firmware name, completion, mailbox client/channel, ops, RTC-only flag, and debugfs path.
- `struct wkup_m3_wakeup_src` maps IRQ number to a short source name.
- `struct wkup_m3_scale_data_header` is a packed firmware data header with magic and sleep/wake offsets.
- `struct wkup_m3_ipc_ops` provides callbacks for memory type, resume address, low-power prepare/finish, PM status, wake source, and RTC-only mode.
- Public APIs are `wkup_m3_ipc_get()`, `wkup_m3_ipc_put()`, and `wkup_m3_set_rtc_only_mode()`.

## Control flow
Power-management code obtains the IPC handle, configures memory type and resume address through ops, requests M3 firmware preparation for a low-power state, waits for mailbox/completion synchronization, and finishes low-power handling after resume. Wake source and PM status are queried through ops.

## Dependencies
The header depends on mailbox client definitions and forward-referenced remoteproc, device, completion, mailbox channel, dentry, and I/O memory types supplied by broader kernel includes.

## Integration points
TI SoC PM drivers, remoteproc-managed Wakeup M3 firmware, mailbox transport, debugfs diagnostics, and RTC-only suspend paths integrate through this structure.

## Risks
Firmware contract fields such as scale-data offsets and resume address must match M3 firmware expectations. Mailbox completion races can hang suspend/resume. RTC-only and isolation/VTT configuration are platform-sensitive and can break low-power entry if mismatched.

## Test/build signals
Build for TI AMx3 platforms with mailbox and remoteproc support. Runtime signals include successful deep sleep/standby/idle entry and resume, wake source reporting, PM status requests, voltage scaling data parsing, and RTC-only mode behavior.
