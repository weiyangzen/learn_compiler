# Research: sources/linux/drivers/soc/xilinx/zynqmp_power.c

## Purpose
This file implements the platform driver for Xilinx ZynqMP/Versal power-management callbacks. It bridges firmware-reported suspend, shutdown, and subsystem-restart events into Linux actions such as `pm_suspend()`, `orderly_poweroff()`, and `kernel_restart()`. It also exposes a `suspend_mode` sysfs attribute that selects between firmware suspend policies.

## Important APIs and Data Structures
- `struct zynqmp_pm_work_struct` wraps a `work_struct` plus callback argument storage for deferred PM event processing.
- `struct zynqmp_pm_event_info` tracks Xilinx Event Manager callback registration data so devres cleanup can unregister the same callback.
- `enum pm_suspend_mode` and `suspend_modes[]` define the sysfs-visible suspend mode values.
- Firmware APIs used here include `zynqmp_pm_get_api_version()`, `zynqmp_pm_get_family_info()`, `zynqmp_pm_set_suspend_mode()`, `zynqmp_pm_system_shutdown()`, and `zynqmp_pm_invoke_fn(GET_CALLBACK_DATA, ...)`.
- Event-manager APIs are `xlnx_register_event()` and `xlnx_unregister_event()`.

## Control Flow
Probe first verifies that the PM firmware API version is new enough. It then tries the Xilinx Event Manager path by registering `suspend_event_callback()`. If that succeeds, the driver allocates work items for suspend and subsystem restart, determines the family-specific APU node ID, and registers `subsystem_restart_event_callback()` for `EVENT_SUBSYSTEM_RESTART`.

If the Event Manager path returns unavailable/access errors, probe falls back to either mailbox receive callbacks when a `mboxes` property exists or a threaded IRQ handler when an `interrupts` property exists. Mailbox and Event Manager paths defer suspend/shutdown handling to workqueue callbacks, while the raw IRQ path directly fetches callback data and invokes suspend or poweroff from `zynqmp_pm_isr()`.

The subsystem restart worker validates that a `PM_NOTIFY_CB` with `EVENT_SUBSYSTEM_RESTART` was received, asks firmware to set subsystem shutdown scope, then calls `kernel_restart(NULL)`. The suspend worker handles `SUSPEND_SYSTEM_SHUTDOWN` and `SUSPEND_POWER_REQUEST`.

## Dependencies
This driver depends on Linux platform-device probing, OF matching, workqueues, sysfs device attributes, mailbox clients, and reboot/suspend core APIs. It requires Xilinx firmware headers for callback IDs, node IDs, event constants, and PM invoke functions.

## Integration Points
- Device tree binding is via compatible string `xlnx,zynqmp-power`.
- The Event Manager integration is the preferred callback transport.
- The mailbox fallback expects an `"rx"` channel and acknowledges received IPI messages by sending a NULL mailbox message.
- The IRQ fallback expects callback data to be retrievable through `GET_CALLBACK_DATA`.
- The `suspend_mode` sysfs file calls into firmware and mirrors the selected mode in a module-global variable.

## Risks
- `zynqmp_pm_remove()` frees the mailbox channel only when `!rx_chan`, which appears inverted because `mbox_free_channel()` should only be called for a valid channel.
- The mailbox receive path copies `sizeof(msg->len)` bytes from `msg->data` into `payload`, which is only the size of the length field rather than the payload buffer size; this is a suspicious truncation risk.
- The work pointers are global, so multiple devices would share state even though this driver is structured as a platform driver.
- Unsupported callback reasons are logged but otherwise dropped.
- The sysfs `suspend_mode` state is global and assumes firmware accepts the same mode for the active platform.

## Test and Build Signals
- Build coverage comes from compiling the platform driver with the Xilinx firmware, event-manager, mailbox, and PM symbols enabled.
- Runtime validation should check all three transports: Event Manager, mailbox, and threaded IRQ fallback.
- Sysfs testing should read and write `suspend_mode`, including invalid values and both `standard` and `power-off`.
- Suspend/restart testing needs firmware that can emit `PM_INIT_SUSPEND_CB` and `PM_NOTIFY_CB` events.
