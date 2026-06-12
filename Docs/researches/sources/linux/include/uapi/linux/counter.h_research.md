# Research: sources/linux/include/uapi/linux/counter.h

## Purpose
This header defines the character-device ABI for Linux Counter devices, including component identification, event watches, event records, and standard count/signal/action enum values.

## Important APIs/Data Structures
`struct counter_component` identifies a component by type, scope, parent, and ID. `struct counter_watch` binds a component to an event type and channel. `struct counter_event` returns timestamp, value, watch metadata, and status. Ioctls are `COUNTER_ADD_WATCH_IOCTL`, `COUNTER_ENABLE_EVENTS_IOCTL`, and `COUNTER_DISABLE_EVENTS_IOCTL`.

## Control Flow
Userspace queues one or more watches, enables event monitoring, then reads `struct counter_event` records from the character device. Disabling events stops the active watch set; enabling replaces any previous set and clears queued watches.

## Dependencies
The header depends on Linux ioctl and fixed-width type definitions.

## Integration Points
It integrates counter character devices, sysfs component identifiers, quadrature/counter hardware drivers, and event-driven measurement applications.

## Risks
Watch component IDs must match sysfs component IDs, so userspace must discover them correctly. Event channels are device-specific, and status fields can report per-event errors.

## Test/Build Signals
Build signals include counter tools compiling with ioctl numbers. Runtime signals include watch registration, event enable/disable behavior, timestamped events for overflow, threshold, index, capture, and direction changes, and correct status propagation.
