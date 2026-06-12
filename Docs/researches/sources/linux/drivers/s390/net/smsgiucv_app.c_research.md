# Research: sources/linux/drivers/s390/net/smsgiucv_app.c

## Purpose
This file implements a consumer of the SMSG IUCV driver that turns z/VM CP special messages with the `APP` prefix into userspace uevents. It optionally filters messages by sender user ID and exposes received message content through uevent environment variables.

## Important APIs/Data Structures
- Module parameter `sender` limits accepted SMSGs to a configured z/VM user ID.
- `struct smsg_app_event` stores a queue node, a contiguous environment buffer, and a `char *envp[4]` array.
- `smsg_app_event_alloc()` builds `SMSG_SENDER=`, `SMSG_ID=`, and `SMSG_TEXT=` environment strings.
- `smsg_event_queue`, `smsg_event_queue_lock`, and `smsg_event_work` queue uevent delivery out of callback context.
- `smsg_app_dev` is the device whose kobject emits `KOBJ_CHANGE` events.

## Control Flow
Module init verifies z/VM, finds the base `SMSGIUCV` driver on the IUCV bus, allocates and registers an IUCV device, uppercases the optional sender filter, and registers `smsg_app_callback()` for the `APP` prefix. The callback filters by sender, strips the `APP` prefix and leading whitespace, ignores empty messages, allocates an event, queues it under a spinlock, and schedules work. The work function takes a device reference, splices queued events into a local list, emits `kobject_uevent_env()` for each event, frees the event, and drops the device reference. Exit unregisters the callback, cancels and flushes work, drains queued events, and unregisters the device.

## Dependencies
The file depends on Linux module, device, kobject, workqueue, list, spinlock, allocation, and character helpers; S/390 machine detection and IUCV device allocation; and `smsgiucv.h` for the base driver name and callback APIs.

## Integration Points
It integrates with `smsgiucv.c` through prefix callback registration. It integrates with userspace through uevents emitted from the `smsgiucv_app` device. The optional `sender` module parameter provides policy control over accepted z/VM senders.

## Risks
The callback can run in a constrained context, so allocation uses `GFP_ATOMIC` and event delivery is deferred to workqueue context. Message text is included in a uevent environment variable, so very long messages increase allocation size and userspace parsing exposure. Sender filtering uppercases the module parameter in place and compares exactly against the sender emitted by the base driver. Exit manually invokes the worker after cancellation to flush any events queued before callback unregistration completed.

## Test/Build Signals
Build signals include successful linking against exported SMSG callback APIs and IUCV device helpers. Runtime checks include module init failing outside z/VM or without the base driver, accepting only `APP` messages, sender filtering behavior, uevents containing `SMSG_SENDER`, `SMSG_ID=APP`, and `SMSG_TEXT`, and clean unload with no queued event leaks.
