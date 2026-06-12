# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_uevent.c

## Purpose
Sends IOSM modem state notifications to user space as kernel uevents. It wraps event string formatting and schedules delivery in process context through a work item.

## Important APIs/Data Structures
Exports `ipc_uevent_send`. Uses `struct ipc_uevent_info`, which stores the target `struct device`, formatted event string, and `struct work_struct`. Events are emitted as an environment entry named `IOSM_EVENT=<event>`.

## Control Flow
`ipc_uevent_send` allocates an info object with `GFP_ATOMIC`, initializes work, stores the device pointer and formatted event string, then calls `schedule_work`. The worker builds a two-entry `envp` array, invokes `kobject_uevent_env` with `KOBJ_CHANGE`, logs failure, and frees the info object.

## Dependencies
Depends on Linux device/kobject APIs, slab allocation, global workqueues, and the event constants declared in the header.

## Integration Points
IOSM modem state and error paths call `ipc_uevent_send` to report events such as modem readiness, crash, coredump readiness, and timeouts. User-space modem managers can listen for the generated `KOBJ_CHANGE` events and inspect `IOSM_EVENT`.

## Risks
The device pointer is stored without taking a reference, so callers must ensure the device remains valid until the scheduled work runs. Allocation uses `GFP_ATOMIC`; memory pressure can silently drop an event. `snprintf` truncates overlong event strings to `MAX_UEVENT_LEN`, which is acceptable for known constants but relevant for new callers.

## Test/Build Signals
Builds with IOSM. Tests should trigger each defined event and validate udev/kobject environment content. Runtime failure is visible through `pr_err("uevent %s failed to sent", ...)`; allocation failure has no log.
