# Research: sources/linux/drivers/usb/gadget/legacy/raw_gadget.c

## Purpose

`raw_gadget.c` implements `/dev/raw-gadget`, a low-level user-space ABI for driving a USB gadget almost directly. User space initializes a target UDC, receives connect/control/bus events, services EP0, enables endpoints from descriptors, and performs synchronous endpoint I/O through ioctls.

## Important APIs and Data Structures

`struct raw_dev` is the per-open device state. It owns a `usb_gadget_driver`, selected UDC names, EP0 request, endpoint array, event queue, state machine, kref, and lock. `struct raw_ep` tracks each non-control endpoint, its descriptor, request, enabled/queued/disabling flags, and status. `struct raw_event_queue` combines a spinlock, semaphore, and fixed-size event array. The ABI is the `USB_RAW_IOCTL_*` family from `uapi/linux/usb/raw_gadget.h`.

## Control Flow

`raw_open()` creates a new device in opened state. `USB_RAW_IOCTL_INIT` validates speed and names, allocates a unique driver name, and fills `usb_gadget_driver` callbacks. `USB_RAW_IOCTL_RUN` registers the driver, and `gadget_bind()` verifies the requested UDC, allocates EP0 request state, discovers endpoints, queues a connect event, and pins the object. Bus and setup callbacks queue events. User space fetches events, answers or stalls EP0, enables endpoints, performs reads/writes, sets configured state, updates VBUS draw, and disables endpoints. `raw_release()` unregisters the gadget driver and drops references.

## Dependencies

The file depends on miscdevice registration, IDA, krefs, semaphores, user-copy helpers, USB gadget core, composite delayed-status semantics, and the raw-gadget UAPI.

## Integration Points

It binds to an existing UDC by exact gadget name and `udc_name`, using `match_existing_only`. Endpoint matching uses `usb_gadget_ep_match_desc()`. Requests are queued through normal `usb_ep_queue()` and completed by callbacks that unblock ioctl waiters.

## Risks

The ABI deliberately exposes sharp USB control. It permits arbitrary descriptors subject to local maxpacket and matching checks, so UDC bugs can be reachable. Only one request per endpoint is allowed. Event queue overflow transitions the device to failed state. EP0 pending-direction flags and delayed-status behavior must stay synchronized with user-space responses.

## Test and Build Signals

Build with raw gadget support and a usable UDC, often `dummy_hcd` for tests. Runtime signals include successful init/run, connect event fetch, control event handling for enumeration, endpoint info reporting, endpoint enable/read/write, halt/wedge ioctls, disconnect/reset/suspend/resume events, and clean release during pending waits.
