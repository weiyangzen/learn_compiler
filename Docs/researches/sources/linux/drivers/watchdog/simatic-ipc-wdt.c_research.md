# Research: sources/linux/drivers/watchdog/simatic-ipc-wdt.c

## Purpose
This Siemens SIMATIC IPC watchdog driver supports specific 227E and 427E industrial PC modes. It programs watchdog enable and trigger I/O ports, configures reset-safe pins, records watchdog reset boot status, and exposes the device through the watchdog framework.

## Important APIs/data structures
The important globals are resource descriptors for `WD_ENABLE_IOADR`, `WD_TRIGGER_IOADR`, `GP_STATUS_REG_227E`, and the p2sb-derived memory resource. `wdd_data` is the single watchdog device. Operations include `wd_start()`, `wd_stop()`, `wd_ping()`, and `wd_set_timeout()`, with timeout selection through `wd_timeout_table`.

## Control flow
Probe inspects `struct simatic_ipc_platform` platform data to accept only supported device modes. It reserves watchdog I/O ports, optionally maps the 427E GPIO community address via `p2sb_bar()`, runs `wd_setup()` to select macro mode and detect `WD_TRIGGERED`, enables the secondary reset path, sets nowayout and stop-on-reboot policy, and registers the watchdog. Start and stop toggle `WD_ENABLED`; ping reads the trigger port.

## Dependencies
The driver depends on x86 platform data from `simatic-ipc-base.h`, the p2sb helper for 427E memory discovery, port I/O helpers, platform devices, resource management, and the watchdog framework.

## Integration points
It is bound as a platform driver named by `KBUILD_MODNAME` and is expected to be instantiated by the SIMATIC IPC base platform code with valid `simatic_ipc_platform` data. It uses `devm_watchdog_register_device()` and `watchdog_stop_on_reboot()`.

## Risks
The watchdog device and mapped reset base are global, so the implementation assumes one device. The 227E GP status resource is manually released after setup, making later ownership unclear but intentional for this port. Timeout values are quantized to the closest table entry, not arbitrary seconds.

## Test/build signals
Build requires the x86 p2sb and SIMATIC platform-data interfaces. Runtime tests should cover 227E and 427E probe paths, busy I/O regions, p2sb failures, timeout rounding, bootstatus warning, and start/stop/ping register effects.
