# Research: sources/linux/drivers/watchdog/watchdog_core.c

## Purpose
This file is the central watchdog registration core. It validates `struct watchdog_device` instances, assigns watchdog IDs, registers character-device plumbing through `watchdog_dev_*`, manages deferred registration before miscdevice/char-device infrastructure is ready, and wires optional reboot, restart, and PM notifier behavior.

## Important APIs/data structures
Important exports are `watchdog_init_timeout()`, `watchdog_set_restart_priority()`, `watchdog_register_device()`, `watchdog_unregister_device()`, and `devm_watchdog_register_device()`. Internal state includes `watchdog_ida`, `stop_on_reboot`, `wtd_deferred_reg_list`, `wtd_deferred_reg_mutex`, and `wtd_deferred_reg_done`.

## Control flow
`watchdog_init_timeout()` validates module and firmware `timeout-sec` values against watchdog bounds. Registration validates mandatory operations, allocates an OF alias ID or a free ID up to `MAX_DOGS`, calls `watchdog_dev_register()`, retries ID allocation when legacy minor 0 is busy, applies global stop-on-reboot policy, and registers reboot/restart/PM notifiers as requested. Early registrations are queued until `watchdog_init()` calls `watchdog_dev_init()` and drains the deferred list.

## Dependencies
The file depends on watchdog public APIs, `watchdog_core.h`, IDA allocation, OF aliases, generic properties, reboot/restart notifier APIs, PM notifiers, and tracepoints from `trace/events/watchdog.h`.

## Integration points
Every modern watchdog driver in this group that calls `watchdog_register_device()` or `devm_watchdog_register_device()` integrates here. `watchdog_dev_register()` and `watchdog_dev_unregister()` are implemented outside this file but are the bridge to character-device user access.

## Risks
Registration requires `.start` and either `.stop` or `max_hw_heartbeat_ms`; drivers without stop must set hardware heartbeat limits correctly. Deferred registration failure handling logs but does not propagate to the original caller once deferred. Global `stop_on_reboot` can override per-driver policy.

## Test/build signals
Build should validate exported symbols, tracepoint creation, and core/header linkage. Runtime tests should cover timeout property precedence, invalid min/max reset, OF alias ID allocation, legacy ID 0 busy retry, deferred registration and deletion before init, reboot/restart/PM notifier registration, and devm cleanup.
