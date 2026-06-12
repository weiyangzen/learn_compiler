# Research: sources/linux/drivers/char/ipmi/ipmi_watchdog.c

## Purpose
Exposes an IPMI-backed Linux watchdog device. It translates watchdog ioctls and file operations into IPMI `SET_TIMER`, `GET_TIMER`, and `RESET_TIMER` commands, while also integrating panic, reboot, and pretimeout handling.

## Important APIs/data structures
- Global policy/config state: `timeout`, `pretimeout`, `panic_wdt_timeout`, `action_val`, `preaction_val`, `preop_val`, `nowayout`, `start_now`.
- `ipmi_set_timeout()` / `__ipmi_set_timeout()`: serialize and send watchdog configuration updates.
- `__ipmi_heartbeat()`: issues the watchdog reset command, with retry/recovery when the BMC appears to have reset.
- `ipmi_ioctl()` and `ipmi_unlocked_ioctl()`: implement the Linux watchdog ioctl surface.
- Registration helpers: `ipmi_register_watchdog()` and `ipmi_unregister_watchdog()` manage the `ipmi_user` and the `/dev/watchdog` miscdevice.
- Integration callbacks in `ipmi_hndlrs`: receive replies and pretimeout notifications from the IPMI core.

## Control flow
- Module init registers IPMI interface watchers and notifier hooks, then binds to the selected IPMI interface when available.
- Opening the misc device claims single-user ownership and can arm the timer on first heartbeat.
- Ioctls and writes update timeout/policy state, push settings with `SET_TIMER`, and send heartbeats with `RESET_TIMER`.
- Pretimeouts can trigger panic, async readable data, or no extra action depending on `preop`.
- Panic/reboot paths switch to special run-to-completion IPMI calls so the watchdog can be disabled or extended safely during shutdown or crash handling.

## Dependencies
- Generic IPMI message/user APIs and the Linux watchdog framework.
- Notifier, reboot, NMI, waitqueue, completion, and miscdevice infrastructure.

## Integration points
- Presents the standard watchdog character device interface to userspace.
- Hooks into IPMI interface add/remove notifications and into panic/reboot notifier chains.
- Uses IPMI message callbacks rather than direct MMIO/PIO access.

## Risks
- Heavy global state means interface rebinding and parameter changes must be serialized correctly.
- Panic/NMI behavior is architecture-sensitive; the special NMI pretimeout path is only enabled on x86.
- If the BMC resets mid-flight, the driver has to infer that condition from command responses and reconstruct watchdog state.

## Test/build signals
- Build signals include `module_init/module_exit`, numerous module parameters, the miscdevice named `watchdog`, and optional NMI support behind `CONFIG_X86`.
- Runtime signals include watchdog ioctl behavior, async readable pretimeout data, and logs when the controller resets or timeout programming fails.
