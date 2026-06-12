# Research: sources/linux/drivers/iio/industrialio-event.c

## Purpose
- Implements IIO event delivery to userspace, event sysfs attribute generation, event ioctl support, and lifecycle management for per-device event interfaces.
- Converts `struct iio_event_spec` masks into ABI attributes and exposes detected events through an anon inode file descriptor.

## Important APIs/data structures
- `struct iio_event_interface` holds a wait queue, fixed-size event kfifo, dynamic event sysfs attribute list, busy flags, sysfs group, read mutex, and ioctl handler.
- `iio_push_event()` is the exported producer API used by drivers to enqueue event IDs and timestamps.
- `iio_event_chrdev_fileops` implements event fd read, poll, and release.
- Event text tables map event type, direction, and info enums to sysfs postfix strings.
- Registration helpers include `iio_device_register_eventset()`, `iio_device_wakeup_eventset()`, and `iio_device_unregister_eventset()`.

## Control flow
- Device registration calls `iio_device_register_eventset()`. If static event attrs or dynamic channel event specs exist, it allocates `struct iio_event_interface`, initializes kfifo/waitqueue/read lock, builds dynamic attrs from every channel's event specs, combines them with static `event_attrs`, registers an `events` sysfs group, and adds an ioctl handler.
- Userspace calls the main IIO ioctl `IIO_GET_EVENT_FD_IOCTL`; `iio_event_getfd()` serializes with `mlock`, enforces one open event fd through the busy bit, references the IIO device, creates an anon read-only fd, and resets the event fifo output side.
- Drivers call `iio_push_event()` after obtaining a valid IIO device reference. If the event fd is open, the event is inserted into the kfifo and poll waiters are woken.
- Event fd reads block until the kfifo has data or the device unregisters, use `read_lock` around `kfifo_to_user()`, and support nonblocking `-EAGAIN`.
- Event sysfs state and value reads/writes dispatch to driver callbacks: `read_event_config`, `write_event_config`, `read_event_value`, `write_event_value`, and optional `read_event_label`.
- Unregister removes the ioctl handler, frees dynamic event attributes and group attrs, releases the event interface, and wakeup is used during device removal so blocking readers exit.

## Dependencies
- Depends on anon inodes, file operations, kfifo, wait queues, poll, user copy, mutexes, allocation, IIO sysfs helpers, IIO event ABI definitions, and the opaque IIO core state.
- Requires channel event metadata in `struct iio_chan_spec` and event callbacks in `struct iio_info`.
- Uses `iio_format_value()` and `iio_str_to_fixpoint()` from the IIO core for event value ABI formatting/parsing.

## Integration points
- Registered by `industrialio-core.c` during `__iio_device_register()` and unregistered from both explicit unregister and final device release paths.
- Exposes event fds through the main IIO character-device ioctl dispatcher.
- Shares timestamp clock sysfs exposure with the core: devices with event interfaces can expose `current_timestamp_clock`.
- Triggered event users can combine this event queue with poll functions allocated by `industrialio-triggered-event.c`.

## Risks
- The event kfifo depth is fixed at 16 entries; bursts can drop events because `kfifo_put()` failure is ignored beyond not waking readers.
- The producer-side comment requires callers to avoid concurrent `iio_push_event()` calls for the same device; violating that can corrupt ordering or fifo state.
- Only one event fd can be open because of the busy bit, which is ABI behavior but can surprise multi-consumer users.
- Dynamic sysfs names depend on event type/direction/info enum table coverage; unsupported enum values return `-EINVAL`.
- Blocking readers must observe `indio_dev->info == NULL` during unregister to avoid hanging on removed devices.

## Test/build signals
- Build signals include event fileops, ioctl handler registration, kfifo declarations, and linkage with IIO core formatting helpers.
- Sysfs tests should validate generated event attributes for separate, shared-by-type, shared-by-dir, shared-by-all, and label cases.
- Runtime tests should cover event fd acquisition, single-open `-EBUSY`, blocking and nonblocking reads, poll readiness, fifo reset on open, event wakeup on unregister, and driver callback error propagation.
- Stress tests should exercise event bursts beyond fifo capacity and concurrent userspace read behavior.
