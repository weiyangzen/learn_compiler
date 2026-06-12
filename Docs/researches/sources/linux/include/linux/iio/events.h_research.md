# Research: sources/linux/include/linux/iio/events.h

## Purpose
Defines the kernel-side helpers for composing Industrial I/O event identifiers that are sent through the IIO event interface. It is intentionally small and keeps event-code bit layout aligned with the UAPI event definitions.

## Important APIs/Data Structures
`_IIO_EVENT_CODE()` packs channel type, differential flag, modifier, direction, event type, and channel numbers into a 64-bit code. `IIO_MOD_EVENT_CODE()`, `IIO_UNMOD_EVENT_CODE()`, and `IIO_DIFF_EVENT_CODE()` are the driver-facing wrappers for modified, unmodified, and differential channels.

Representative macros/constants: `_IIO_EVENTS_H_`, `_IIO_EVENT_CODE`, `IIO_MOD_EVENT_CODE`, `IIO_UNMOD_EVENT_CODE`, `IIO_DIFF_EVENT_CODE`.

## Control Flow
Drivers select the wrapper matching the channel form; the macro shifts each field into the fixed event-code layout; userspace later decodes the same layout through the IIO event ABI.

## Dependencies
- Direct includes: `linux/iio/types.h`, `uapi/linux/iio/events.h`.

## Integration Points
Used by IIO drivers when reporting threshold, magnitude, change, gesture, or other events declared in `struct iio_event_spec`.

## Risks
The bit positions are ABI-sensitive. Supplying an inconsistent differential flag, modifier, or channel number creates event codes that consumers cannot interpret correctly.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
