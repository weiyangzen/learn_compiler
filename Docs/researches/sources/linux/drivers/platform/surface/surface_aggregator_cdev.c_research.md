# Research: sources/linux/drivers/platform/surface/surface_aggregator_cdev.c

## Purpose

This file provides the `/dev/surface/aggregator` misc character device for debugging and development access to the Surface Aggregator controller. It lets userspace issue synchronous SSAM requests, enable/disable events, register event observers, and read queued events.

## Important APIs/Data Structures

- `struct ssam_cdev` owns the misc device, SSAM controller pointer, shutdown flag, global lock, client list, and reference count.
- `struct ssam_cdev_client` represents an open file with notifier slots, read/write locks, a 4096-byte event FIFO, waitqueue, and fasync state.
- `struct ssam_cdev_notifier` wraps `ssam_event_notifier` and points back to the client that receives events.
- File operations include open, release, read, poll, fasync, unlocked ioctl, and compat ioctl.
- IOCTL handlers implement `SSAM_CDEV_REQUEST`, notifier register/unregister, and event enable/disable operations.

## Control Flow

- Module init creates a platform device and registers an asynchronous platform driver. Probe binds to the SSAM controller, allocates the cdev state, and registers the misc node as `surface/aggregator`.
- Open allocates a per-client object, references the cdev, initializes locks/FIFO/waitqueue, and attaches the client unless shutdown has started.
- `SSAM_CDEV_REQUEST` copies a userspace request descriptor, allocates kernel payload/response buffers, performs `ssam_request_do_sync()`, copies response bytes back, and always attempts to write response length and request status.
- Notifier registration validates target category as an event category, creates observer notifiers that do not enable events, and stores them in a per-client array indexed by event ID.
- Event callbacks translate SSAM events into `ssam_cdev_event` records, append header and payload to the client FIFO, then wake blocking, polling, and async readers.
- Release unregisters all client notifiers, detaches the client, destroys locks, drops the cdev reference, and frees the client.
- Remove marks the device shut down, unregisters all client notifiers, wakes clients with hangup/error signals, nulls controller/device pointers under lock, deregisters the misc device, and drops the final cdev reference.

## Dependencies

- Uses Linux miscdevice, file operations, ioctl, kfifo, poll, fasync, rwsems, mutexes, vmalloc, uaccess, platform device, and kref APIs.
- Depends on SSAM controller, serial hub event ID helpers, and UAPI-like cdev structures from `<linux/surface_aggregator/cdev.h>`.
- Uses `ssam_client_bind()` for controller lifetime ordering.

## Integration Points

- Userspace integrates through `/dev/surface/aggregator` with ioctls, blocking/nonblocking reads, poll/epoll, and SIGIO.
- The SSAM event registry integrates through observer notifiers registered on behalf of each open client.
- The SSAM controller executes synchronous requests and event enable/disable commands requested by userspace.

## Risks

- The device is explicitly for debugging/development, so userspace can issue broad SSAM commands that may affect firmware state.
- Event FIFO overflow drops events and only logs a warning; readers may miss state transitions.
- `ssam_cdev_notifier_unregister_all()` loops over all possible event indices and calls unregister with target category `i + 1`; this relies on event/category helper mappings staying stable.
- Shutdown must coordinate client list locking, cdev access locking, notifier unregister, and lingering open files without allowing controller access after unbind.
- Response length/status are written back even after earlier errors, so userspace should inspect both ioctl return and embedded request status.

## Test/Build Signals

- Build signal: compiles when SSAM controller and cdev UAPI headers are available.
- Runtime signal: `/dev/surface/aggregator` appears after the driver binds and disappears on module unload.
- Userspace tests should cover a simple request, response copyout, invalid user pointers, notifier registration/unregistration, event FIFO read, poll wakeup, fasync notification, nonblocking empty read, and device removal while files remain open.
