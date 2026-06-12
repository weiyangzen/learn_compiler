# Research: sources/linux/drivers/input/serio/serio.c

## Purpose
This file implements the Linux serio bus core. It registers the `serio` bus, manages serio port and serio driver lifetime, performs matching and binding, delivers bytes from hardware ports to attached protocol drivers, and serializes slow connect/reconnect/rescan work through an event workqueue.

## Important APIs/Data Structures
Key exported APIs are `__serio_register_port`, `serio_unregister_port`, `serio_unregister_child_port`, `__serio_register_driver`, `serio_unregister_driver`, `serio_open`, `serio_close`, `serio_interrupt`, `serio_rescan`, and `serio_reconnect`. The file relies on `struct serio`, `struct serio_driver`, `struct serio_device_id`, and local `struct serio_event`. The global `serio_mutex` protects bus-wide topology and driver changes, while `serio->lock` protects interrupt dispatch and driver pointer updates.

## Control Flow
Port registration initializes a device, queues `SERIO_REGISTER_PORT`, and later `serio_handle_event()` calls `serio_add_port()`. Device core matching uses `serio_bus_match()` and driver probe calls the driver's `connect()` callback. Incoming data enters `serio_interrupt()`, which forwards to `drv->interrupt()` or queues a rescan for unclaimed clean bytes. Rescan disconnects the current driver and tries driver attach again. Reconnect tries a driver's reconnect callback and falls back to rescan.

## Dependencies
The implementation depends on the driver core, workqueues, mutexes, spinlocks, module references, sysfs attributes, PM callbacks, and `<linux/serio.h>`. It is also consumed by serio host drivers and protocol drivers throughout the input subsystem.

## Integration Points
It exposes the `serio_bus` for driver registration and sysfs files such as `modalias`, `drvctl`, `bind_mode`, and `id/*`. Uevents publish serio IDs for module autoloading. Host drivers register ports; protocol drivers bind through ID tables and callbacks.

## Risks
The event queue preserves ordering between distinct event types while suppressing duplicates, so incorrect queue manipulation can cause missed rescans or stale bindings. Port teardown is tree-shaped because drivers may register child ports, making child destruction order important. Interrupt delivery depends on synchronizing `serio->drv` updates with paused RX and locks.

## Test/Build Signals
Build coverage requires `serio_bus` registration at `subsys_initcall`. Runtime signals include `/sys/bus/serio` population, correct modalias uevents, successful bind/unbind via `drvctl`, and serio drivers receiving interrupts after `serio_open()`.
