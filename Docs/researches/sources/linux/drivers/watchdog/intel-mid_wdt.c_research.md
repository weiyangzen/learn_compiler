# Research: sources/linux/drivers/watchdog/intel-mid_wdt.c

## Purpose
Watchdog driver for Intel MID platforms using SCU IPC commands. It programs normal timeout and fixed pretimeout values and handles pretimeout IRQ notification.

## Important APIs/data structures
- `struct mid_wdt` embeds `watchdog_device`, IRQ number, and SCU IPC device pointer.
- `wdt_command()` sends `IPC_WATCHDOG` commands for enable, keepalive, and disable.
- `mid_wdt_ops` implements start, stop, and ping.
- Constants define a fixed 15-second pretimeout and valid timeout range of 16 to 170 seconds.

## Control flow
Probe allocates state, obtains the platform IRQ and SCU IPC device, requests the IRQ, initializes watchdog info/ranges/default timeout, sets driver data and nowayout, and registers the watchdog. Start sends an IPC enable command containing timeout and pretimeout bytes. Ping sends keepalive. Stop sends disable. The IRQ handler calls `watchdog_notify_pretimeout()`.

## Dependencies
Depends on Intel SCU IPC (`intel_scu_ipc_dev_*`), platform IRQ resources, watchdog core, and interrupt handling.

## Integration points
Binds to platform device alias `intel_mid_wdt`. The watchdog core exposes userspace ABI while SCU firmware performs hardware control. The IRQ is a pretimeout integration point.

## Risks
The fixed 15-second pretimeout constrains minimum timeout and must match firmware expectations. IPC command failures directly break watchdog operations. Probe depends on a platform IRQ and SCU IPC device being available. No set-timeout op is exposed, so user timeout changes are constrained by core behavior around start.

## Test/build signals
Build with Intel MID/SCU IPC support. Runtime tests should confirm probe resource discovery, IPC enable/keepalive/disable command success, and pretimeout IRQ notification.
