# Research: sources/linux/drivers/watchdog/wdrtas.c

## Purpose
`wdrtas.c` is a PowerPC RTAS watchdog miscdevice driver. It controls firmware surveillance through RTAS calls and optionally exposes a temperature miscdevice.

## Important APIs/data structures
The driver uses RTAS tokens for `set-indicator`, `event-scan`, `get-sensor-state`, and `ibm,get-system-parameter`. File operations implement `/dev/watchdog` write, ioctl, open, and release. It maintains `wdrtas_interval`, a single-open atomic, an `expect_close` magic-close byte, and a reboot notifier.

## Control flow
Init resolves required RTAS tokens, registers watchdog and optional temperature miscdevices, registers a reboot notifier, and initializes the interval from RTAS or a default. Open enforces single-open, starts surveillance, and performs keepalive via event scan. Writes scan for `V` when nowayout is disabled and perform keepalive. Ioctls expose support/status/bootstatus/temp, enable/disable, keepalive, and timeout operations. Close stops only after magic close; otherwise it warns and keeps the watchdog alive. Reboot notifier stops surveillance for shutdown/halt.

## Dependencies
The driver depends on PowerPC RTAS firmware interfaces, `rtas_call()`, `rtas_get_sensor()`, the shared `rtas_data_buf`, miscdevice APIs, standard watchdog ioctl constants, and reboot notifier infrastructure.

## Integration points
Userspace uses the legacy `/dev/watchdog` node and, if available, `/dev/temperature`. The driver bypasses the generic watchdog core and implements the legacy miscdevice API directly.

## Risks
Status and boot status are TODO stubs returning zero. RTAS interval units are minutes while userspace uses seconds, creating rounding behavior. Keepalive drains and dumps event-scan data, which may be noisy or slow. The shared RTAS data buffer requires correct locking. Failure to stop on reboot can cause a later firmware-triggered reset.

## Test/build signals
Build requires PowerPC RTAS support. Runtime validation needs RTAS-capable hardware or emulation for token discovery, open/write/close behavior, timeout round-tripping, optional temperature reads, reboot notifier behavior, and missing-token fallback paths.
