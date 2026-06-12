# Research: sources/linux/drivers/watchdog/watchdog_dev.c

## Purpose
`watchdog_dev.c` is the generic watchdog character-device layer. It exposes registered watchdog devices as `/dev/watchdogN`, preserves the legacy `/dev/watchdog` misc node for watchdog0, implements the common watchdog ioctl/write/open/release API, and supplies framework-managed heartbeat and hrtimer pretimeout support when hardware limits require it.

## Important APIs/data structures
Key public entry points are `watchdog_dev_register()`, `watchdog_dev_unregister()`, `watchdog_set_last_hw_keepalive()`, `watchdog_dev_init()`, `watchdog_dev_exit()`, `watchdog_dev_suspend()`, and `watchdog_dev_resume()`. The core state is `struct watchdog_core_data`, reached through `wdd->wd_data`, containing the cdev/device objects, mutex, worker, heartbeat timer, pretimeout timer, last keepalive timestamps, open deadline, and per-device status bits. File operations are `watchdog_write()`, `watchdog_ioctl()`, `watchdog_open()`, and `watchdog_release()`.

## Control flow
Registration allocates `watchdog_core_data`, initializes the device and cdev, attaches sysfs groups, initializes kthread work and hrtimers, registers the legacy miscdevice for id 0, adds the cdev, and schedules framework pings if hardware was already running. Open enforces single-open, starts the watchdog, pins the owning module/device when needed, and disables the pre-userspace open deadline. Writes scan for magic close character `V` and ping. Ioctls dispatch optional driver-specific ioctls first, then handle standard watchdog commands for status, enable/disable, keepalive, timeout, pretimeout, and time-left. Release stops only when magic close or non-magicclose policy permits; otherwise it pings and leaves hardware running.

## Dependencies
This file depends on the watchdog core contracts in `watchdog_core.h`, `struct watchdog_device`, `struct watchdog_ops`, watchdog status bits, `linux/watchdog.h` ioctl definitions, `cdev`, `miscdevice`, `hrtimer`, and `kthread_worker`. Pretimeout calls are delegated through `watchdog_pretimeout.h`, and tracepoints come from `trace/events/watchdog.h`.

## Integration points
Device drivers call into this layer through the watchdog core registration path. Userspace integrates through `/dev/watchdog*`, standard `WDIOC_*` ioctls, write pings, and sysfs attributes such as `state`, `timeout`, `timeleft`, `nowayout`, `pretimeout`, and governor attributes. Suspend/resume hooks let bus or PM code quiesce and restore framework-generated pings.

## Risks
Correct locking is central: driver callbacks are invoked under `wd_data->lock`, while timer/work cancellation must avoid use-after-free during unregister. Worker timing must respect `min_hw_heartbeat_ms`, `max_hw_heartbeat_ms`, and userspace timeout semantics or the framework may ping too early, too late, or mask a real timeout. Magic-close and nowayout behavior are user-visible safety boundaries. A driver that reports inaccurate hardware-running state can cause module lifetime or boot-enabled watchdog handling errors.

## Test/build signals
Build coverage requires watchdog core, sysfs, hrtimer pretimeout, and pretimeout governor configurations. Runtime tests should cover open/write/release, magic close, nowayout, `WDIOC_SETOPTIONS`, `WDIOC_SETTIMEOUT`, `WDIOC_SETPRETIMEOUT`, boot-enabled hardware takeover, unregister while active, and suspend/resume with active and inactive devices.
