# Research: sources/linux/tools/iio/iio_event_monitor.c

## Purpose

`iio_event_monitor.c` listens for and prints Industrial I/O events from an IIO character device.

## Important APIs and Data Structures

- Static name tables map IIO channel types, modifiers, event types, and directions to text.
- `event_is_known()` validates extracted event-code fields before indexing name tables.
- `print_event()` uses `IIO_EVENT_CODE_EXTRACT_*` macros to decode `struct iio_event_data` IDs.
- `enable_events()` toggles all event `*_en` sysfs knobs when `-a` is requested.
- `IIO_GET_EVENT_FD_IOCTL` obtains the event fd from the device chardev.

## Control Flow

`main()` accepts `<device_name>` or `-a <device_name>`, resolves the name to `/dev/iio:deviceN` when possible, optionally enables all event sysfs knobs, opens the chardev, requests an event fd, closes the main fd, then reads event records forever and prints decoded fields. On exit from read errors, it closes the event fd and disables events if it enabled them.

## Dependencies

The tool depends on IIO event UAPI headers, `/sys/bus/iio/devices`, `/dev/iio:device*`, and shared sysfs helpers from `iio_utils.c`.

## Integration Points

It is built by `tools/iio/Makefile` and demonstrates the IIO event chardev ABI plus optional sysfs event enabling.

## Risks

The event-name tables must be kept aligned with UAPI enum values; unknown values are handled by printing an unknown event. Auto-enabling toggles every `*_en` file in the event directory and may affect live device behavior. The read loop is infinite unless interrupted or an error occurs.

## Test and Build Signals

Build success requires current IIO event/type UAPI headers. Runtime signals include a successful `IIO_GET_EVENT_FD_IOCTL`, optional `Enabling:` messages for event knobs, and printed `Event: time: ...` lines when hardware emits events.
