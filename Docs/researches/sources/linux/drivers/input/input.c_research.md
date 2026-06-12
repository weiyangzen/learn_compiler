# Research: sources/linux/drivers/input/input.c

## Purpose

`input.c` is the Linux input core. It owns input-device allocation and registration, input-handler registration and matching, event normalization and dispatch, device state tracking, procfs/sysfs/uevent exposure, minor allocation, grabs, open/close lifecycle, power-management state restore, and class/character major initialization.

## Important APIs/Data Structures

- Global registries: `input_dev_list`, `input_handler_list`, `input_mutex`, and `input_ida`.
- Core public APIs include `input_allocate_device()`, `devm_input_allocate_device()`, `input_register_device()`, `input_unregister_device()`, `input_register_handler()`, `input_unregister_handler()`, `input_event()`, `input_inject_event()`, `input_open_device()`, `input_close_device()`, `input_grab_device()`, `input_release_device()`, `input_set_capability()`, keymap helpers, timestamp helpers, and minor allocation helpers.
- `input_class` defines the `/sys/class/input` class and `input/%s` devnode naming.
- `input_dev_type` attaches sysfs groups, uevent generation, release cleanup, and PM callbacks.
- Internal event disposition flags decide whether an event reaches handlers, device callbacks, slot staging, or packet flush.

## Control Flow

Subsystem init registers the input class, optional `/proc/bus/input` files, and the input character major range. Drivers allocate an `input_dev`, set capabilities/callbacks, and call `input_register_device()`. Registration validates absinfo, sets `EV_SYN`, cleans impossible bitmaps, tunes event packet buffers, installs default keymap and autorepeat callbacks, adds the device to the driver core, then attaches all matching handlers under `input_mutex`.

Events enter through `input_event()` or `input_inject_event()`. Under `event_lock`, the core filters unsupported or duplicate state, updates key/switch/absolute/LED/sound/repeat state, handles MT slot staging, appends values to the packet buffer, and flushes on `SYN_REPORT` or buffer pressure. `input_pass_values()` sends batches first through filters and then open handles, or only to a grab owner.

Handlers register separately, match devices by `input_device_id`, create `input_handle` links, and receive events through `.event`, `.events`, or `.filter` methods. Unregister paths disconnect handles, release pressed keys, stop timers/pollers, delete devices, and drop references.

## Dependencies

The core depends on driver core devices/classes, procfs/seq_file, character-device major allocation, RCU, mutexes/spinlocks, timers, PM callbacks, IDA, random input mixing, `input-compat.c`, `input-mt.c`, `input-poller.c`, and `ff-core.c` cleanup.

## Integration Points

All input drivers and handlers integrate here. Evdev, joydev, LED bridge, and gameport-derived joystick drivers register handlers or devices through this file's APIs. Userspace observes devices through `/dev/input/*`, `/sys/class/input`, uevents/modaliases, and `/proc/bus/input/devices` and `handlers`.

## Risks

Locking is central: `input_mutex` serializes device/handler lists, `dev->mutex` protects open/grab/inhibit lifecycle, `event_lock` protects event state, and RCU protects handle traversal. Incorrect event disposition can cause duplicate, missing, or stuck input state. Inhibit, suspend, and unregister paths must synthesize releases to avoid stuck keys or contacts. Buffer sizing and MT slot staging must leave room for synthetic sync events.

## Test/Build Signals

Build signals include `subsys_initcall(input_init)` registering cleanly and exported symbols resolving for drivers. Runtime signals include input class and major registration, sysfs capability/modalias files, `/proc/bus/input` output when enabled, handler autoload via uevents, correct event delivery through evdev/joydev, soft autorepeat, grabs, inhibit toggling, and clean unregister without stuck pressed keys or active pollers.
