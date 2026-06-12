# Research: sources/linux/drivers/watchdog/softdog.c

## Purpose
`softdog.c` implements a software-only watchdog using high-resolution timers. It cannot recover from all kernel failures, but it provides the watchdog character-device ABI and can reboot, panic, ignore reboot, or invoke a reboot command when the software timer expires.

## Important APIs/data structures
Global module parameters control `soft_margin`, `nowayout`, `soft_noboot`, `soft_panic`, `soft_reboot_cmd`, and `soft_active_on_boot`. The main timers are `softdog_ticktock` and optional `softdog_preticktock`. `softdog_dev` is the watchdog device, with `softdog_ping()` as start and `softdog_stop()` as stop.

## Control flow
Init applies the timeout, nowayout, and stop-on-reboot policy, initializes hrtimers, optionally enables pretimeout support, optionally starts active-on-boot, and registers the watchdog. Ping starts or restarts the expiry hrtimer and takes a module reference when first armed. Expiry releases the module reference and either logs, panics, schedules a command-based restart thread, or calls `emergency_restart()`. Stop cancels timers and releases the module reference when appropriate.

## Dependencies
The driver depends on hrtimers, workqueues, kthreads, reboot APIs, panic/restart primitives, watchdog core, and optional `CONFIG_SOFT_WATCHDOG_PRETIMEOUT`.

## Integration points
It registers a normal watchdog device with `watchdog_register_device()`, uses `watchdog_stop_on_reboot()`, and calls `watchdog_notify_pretimeout()` for optional pretimeout delivery. Command-based reboot is delegated through a standalone kthread launched by work.

## Risks
Because it is software-only, scheduler stalls, timer failures, or deeper kernel hangs can prevent recovery. `soft_active_on_boot` calls `softdog_ping()` before registration, so module-reference and later registration ordering must remain correct. Command reboot falls back to emergency restart after an extra margin if the graceful path stalls.

## Test/build signals
Build should cover both pretimeout-enabled and disabled configurations. Runtime tests should exercise timeout init bounds, start/stop module references, pretimeout notification, `soft_noboot`, `soft_panic`, reboot command path, emergency restart fallback, and active-on-boot registration.
