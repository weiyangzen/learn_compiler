# Research: sources/linux/drivers/input/serio/serio_raw.c

## Purpose
This file provides a manually bound serio protocol driver that exposes raw bytes from selected serio ports through misc character devices. It emulates raw psaux-style access for debugging or userspace consumers that need direct byte streams.

## Important APIs/Data Structures
The main state is `struct serio_raw`, which stores the circular byte queue, misc device, wait queue, kref, client list, and dead flag. `struct serio_raw_client` holds per-open fasync state. User-facing operations are `serio_raw_open`, `serio_raw_read`, `serio_raw_write`, `serio_raw_poll`, `serio_raw_fasync`, and `serio_raw_release`. Serio callbacks are `serio_raw_connect`, `serio_raw_interrupt`, `serio_raw_reconnect`, and `serio_raw_disconnect`.

## Control Flow
When manually bound to an 8042-style port, `serio_raw_connect()` allocates state, opens the serio port, links it into `serio_raw_list`, and registers a misc device. Interrupt bytes are appended to a 64-byte queue, waiters are woken, and async clients receive `SIGIO`. Reads drain the queue with blocking or nonblocking behavior. Writes copy up to 32 bytes from userspace and send them using `serio_write()`.

## Dependencies
It depends on the serio core, miscdevice infrastructure, wait queues, fasync, krefs, mutexes, and `serio_pause_rx` guards. Its ID table targets `SERIO_8042` and `SERIO_8042_XL`.

## Integration Points
The misc node uses `PSMOUSE_MINOR` first and falls back to a dynamic minor. The driver is marked `manual_bind`, so users or tooling must explicitly bind it through the serio sysfs driver controls.

## Risks
The queue silently drops a byte when it would collide with the tail. Disconnect must wake all blocked readers and fasync clients while file descriptors may still hold references. Writes hold the global raw mutex, so slow or failing lower-level writes affect all raw devices.

## Test/Build Signals
Build is driven by `module_serio_driver(serio_raw_drv)`. Runtime signals include a `serio_rawN` misc device, readable raw bytes after binding, `EPOLLHUP` on disconnect, and correct refusal of access after `dead` is set.
