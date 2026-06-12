# Research: sources/linux/drivers/platform/chrome/cros_ec_chardev.c

## Purpose
This file implements a miscellaneous character device for user-space access to a ChromeOS EC or PD instance. It supports legacy version reads, raw EC command ioctls, direct memory reads where available, and masked MKBP event delivery.

## Important APIs/Data Structures
`struct chardev_priv` is per-open state holding the EC device, notifier, waitqueue, event mask, queued events, queue byte length, and command offset. `struct ec_event` stores one queued event. File operations are open, poll, read, release, and ioctl. Ioctls include `CROS_EC_DEV_IOCXCMD`, `CROS_EC_DEV_IOCRDMEM`, and `CROS_EC_DEV_IOCEVENTMASK`.

## Control Flow
Probe registers a miscdevice named from EC platform data. Open allocates per-file state and registers an MKBP notifier. When events arrive, the notifier filters by event mask and queue capacity, copies event data, appends it to the list, and wakes readers. Read either drains queued events when an event mask is set or returns EC version text in legacy mode. Ioctl paths copy user commands, bound sizes, apply command offsets, call core transfer/readmem callbacks, and copy results back.

## Dependencies
The driver depends on the Chrome EC MFD child model, miscdevice, file operations, notifier chains, waitqueues, poll, uaccess helpers, and Chrome EC command/protocol definitions.

## Integration Points
It binds to platform id `cros-ec-chardev`, normally created under `cros-ec-dev`. User space interacts through `/dev` misc nodes named after the EC instance, such as `cros_ec` or `cros_pd`.

## Risks
Event queues are bounded by `PAGE_SIZE`, so events can be dropped under load. `copy_to_user(buffer, &event->event_type, count)` relies on `event_type` being immediately followed by payload data in `struct ec_event`. Raw command ioctl access is powerful and depends on user-provided sizes being correctly bounded.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC_CHARDEV`. Runtime tests should cover version reads, ioctl command transfer, readmem on LPC-capable systems, event mask setup, blocking/nonblocking reads, poll wakeups, and cleanup on close.
