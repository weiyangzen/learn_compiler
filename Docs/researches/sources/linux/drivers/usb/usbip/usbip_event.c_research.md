# Research: sources/linux/drivers/usb/usbip/usbip_event.c

## Purpose
This file implements the shared USB/IP event-handler workqueue. It serializes shutdown, reset, and unusable transitions for `struct usbip_device` instances across host, VHCI, and VUDC roles.

## Important APIs and Data Structures
`struct usbip_event` links a `usbip_device` into the global `event_list`. The file owns `event_lock`, `event_list`, `worker_context`, `usbip_queue`, and `usbip_work`. Exported APIs are `usbip_start_eh()`, `usbip_stop_eh()`, `usbip_init_eh()`, `usbip_finish_eh()`, `usbip_event_add()`, `usbip_event_happened()`, and `usbip_in_eh()`.

## Control Flow
Callers initialize per-device event state with `usbip_start_eh()`. `usbip_event_add()` sets event bits, avoids duplicate queued entries for the same device, and queues work. The single-thread work handler dequeues devices, takes the device sysfs mutex, runs shutdown first, then reset, then unusable callbacks, clears handled bits, releases the mutex, and wakes waiters. `usbip_stop_eh()` waits until all non-BYE event bits are cleared.

## Dependencies
The file depends on workqueues, spinlocks, waitqueues, task identity, slab allocation, and the `eh_ops` callback table embedded in `struct usbip_device`.

## Integration Points
Host, VHCI, and VUDC setup their own `eh_ops` but rely on this shared dispatcher. RX/TX paths call `usbip_event_happened()` to exit loops. Disconnect paths use `usbip_in_eh()` to avoid recursive shutdown behavior.

## Risks
The event queue stores raw `usbip_device` pointers, so role code must keep devices alive until queued work drains. Event allocation failure leaves event bits set but no queued work item. `worker_context` is a single task pointer, which assumes one event workqueue context.

## Test and Build Signals
Build signals include USB/IP core linking before role modules. Runtime signals include RX/TX threads exiting when events are set, shutdown before reset, `usbip_stop_eh()` returning after callbacks clear bits, no duplicate queued work per device, and safe module exit after `destroy_workqueue()`.
