# Research: sources/linux/drivers/macintosh/adb.c

## Purpose
This file is the Apple Desktop Bus core. It selects an ADB controller, scans and resets the bus, dispatches ADB packets to registered device handlers, exposes `/dev/adb`, and coordinates suspend/resume notifications.

## Important APIs/Data Structures
Global integration points include `adb_client_list`, `adb_request()`, `adb_register()`, `adb_unregister()`, `adb_input()`, `adb_poll()`, `adb_try_handler_change()`, and `adb_get_infos()`. `struct adb_handler` stores per-address handler callbacks and IDs. `struct adbdev_state` stores per-open `/dev/adb` pending/completed request queues. `adb_driver_list` contains configured controller drivers such as MacII, CUDA, IOP, PMU, and MacIO.

## Control Flow
`adb_init()` runs as a device initcall, checks platform type, probes controller drivers in order, initializes the selected controller, creates `/dev/adb`, and schedules a bus reset. `do_adb_reset_bus()` disables autopoll, notifies clients, clears handler state, resets the controller, scans devices, re-enables autopoll, and sends post-reset notification. `adb_request()` packages varargs into an ADB packet and optionally waits synchronously with a completion. `adb_input()` dispatches incoming packets to registered per-address handlers under the handler lock.

The character-device path allocates `adbdev_state` on open, queues writes as ADB requests or internal queries, returns completed replies from read, and frees pending state safely after release.

## Dependencies
It depends on configured ADB controller drivers, notifier chains, platform devices, character-device registration with major 56, completions, kthreads/workqueues for asynchronous probing, mutexes/semaphores/rwlocks/spinlocks, user-copy helpers, and platform PM callbacks.

## Integration Points
ADB controller transports register through `struct adb_driver` definitions compiled in by config. ADB clients such as `adbhid.c` register handlers and receive reset/power notifications through `adb_client_list`. Userspace can interact through `/dev/adb`.

## Risks
Bus probing changes device addresses and handler IDs, so reset races must be blocked by `adb_probe_mutex`. Handler unregister waits for busy callbacks and can spin/yield. The char-device ABI accepts raw ADB packets and must manage pending request lifetime after file close. Suspend paths stop autopoll and hold the probe semaphore until resume.

## Test/Build Signals
Build requires `CONFIG_ADB` plus at least one controller for useful runtime behavior. Runtime signals include controller detection, `/dev/adb` creation, ADB bus scan debug messages, successful handler registration by ADBHID, and working read/write requests through the character device.
