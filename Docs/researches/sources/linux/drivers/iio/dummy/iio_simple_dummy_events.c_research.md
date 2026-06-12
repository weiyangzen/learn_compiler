# Research: sources/linux/drivers/iio/dummy/iio_simple_dummy_events.c

## Purpose
This file implements optional IIO event support for the simple dummy driver. It stores event enable/value state and uses the fake event generator to receive simulated interrupts and push IIO events to userspace.

## Important APIs and Data Structures
The exported-to-main callbacks are `iio_simple_dummy_read_event_config()`, `write_event_config()`, `read_event_value()`, and `write_event_value()`. Registration helpers are `iio_simple_dummy_events_register()` and `iio_simple_dummy_events_unregister()`. The event handler consumes `struct iio_dummy_state` fields including `event_irq`, `event_val`, `event_en`, `event_timestamp`, and fake `regs`.

## Control Flow
Event config reads/writes operate on cached state, validating channel type and event type/direction. Registration obtains a fake IRQ from `iio_dummy_evgen`, stores the register pointer, and requests a threaded IRQ with a top half that timestamps and a thread handler that pushes the event. The handler maps fake `reg_data` values to voltage threshold, running threshold, walking threshold, or steps change events, with activity thresholds checked against cached processed values.

## Dependencies
The file depends on IIO events, IRQ request/free APIs, and the fake event generator header. It relies on the main dummy state layout from `iio_simple_dummy.h`.

## Integration Points
`iio_simple_dummy.c` installs these callbacks in `iio_dummy_info` when `CONFIG_IIO_SIMPLE_DUMMY_EVENTS` is enabled. `iio_dummy_evgen.c` supplies IRQs and fake registers. Userspace triggers events by writing to the `iio_evgen` poke attributes.

## Risks
All event types share a single `event_en` and `event_val`, simplifying the example but not modeling independent hardware registers. The handler ignores `event_en` while pushing events, so enable state is mainly for sysfs demonstration. Unregister assumes a valid allocated IRQ.

## Test/Build Signals
Build requires `IIO_SIMPLE_DUMMY_EVENTS` and the selected event generator. Runtime checks include enabling event attributes, writing threshold values, poking events 0 through 3, observing IIO event codes, and clean unregister releasing the fake IRQ.
