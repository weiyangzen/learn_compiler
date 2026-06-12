# Research: sources/linux/drivers/firmware/arm_scmi/scmi_power_control.c

## Purpose
`scmi_power_control.c` is an SCMI client driver that consumes System Power notifications and turns graceful platform requests into Linux shutdown, reboot, or suspend actions.

## Important APIs/Data Structures
`enum scmi_syspower_state` tracks idle, in-progress, and rebooting states.

`struct scmi_syspower_conf` stores the SCMI device, state mutex, requested transition, SCMI notification notifier, reboot notifier, delayed forceful work, and suspend work.

`scmi_userspace_notifier()` is the SCMI notification callback for `SCMI_EVENT_SYSTEM_POWER_STATE_NOTIFIER`.

`scmi_reboot_notifier()` observes successful kernel reboot/poweroff progress to cancel forceful fallback work.

## Control Flow
Probe acquires the System protocol, allocates state, initializes work items, and registers a notifier for System Power events.

When a notification arrives, unsupported states and forceful requests are rejected. The first valid graceful request sets state to in-progress, stores the required transition, optionally schedules a forceful fallback for 75% of the firmware timeout, and calls `orderly_poweroff()`, `orderly_reboot()`, or schedules suspend.

If graceful completion is too slow, delayed work unregisters the reboot notifier and calls `kernel_power_off()` or `kernel_restart()` after emergency sync in built-in builds.

Resume resets the state to idle.

## Dependencies
The driver depends on the public SCMI protocol API, reboot and PM subsystems, notifier infrastructure, workqueues, timers, mutexes, and orderly poweroff/reboot helpers.

## Integration Points
It binds to SCMI device ID `{ SCMI_PROTOCOL_SYSTEM, "syspower" }`. The SCMI core enforces a unique System Power device, so this driver should be probed once.

## Risks
Only graceful SCMI requests are served; forceful notifications are logged and ignored. Timeout fallback assumes platform-enforced deadlines and can forcibly restart or power off if userspace is hung. State transitions are mutex-protected, but `required_transition` is assigned after state update and relies on notifier serialization semantics.

## Test/Build Signals
The module registers via `module_scmi_driver(scmi_system_power_driver)`. Runtime validation includes SCMI System protocol acquisition, notifier registration, log messages for accepted or ignored requests, orderly transition calls, and fallback work cancellation on reboot notifier events.
