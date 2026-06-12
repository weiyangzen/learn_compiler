# Research: sources/linux/include/linux/iio/triggered_event.h

## Purpose
Declares a helper for installing triggered event support on an IIO device.

## Important APIs/Data Structures
`iio_triggered_event_setup()` wires a trigger handler for event delivery through an IIO device.

Representative macros/constants: `_LINUX_IIO_TRIGGERED_EVENT_H_`.
Representative prototypes/inlines: `irqreturn_t (*thread)(int irq, void *p));`; `void iio_triggered_event_cleanup(struct iio_dev *indio_dev);`.

## Control Flow
Drivers call setup during probe to connect trigger occurrences to IIO event generation.

## Dependencies
- Direct includes: `linux/interrupt.h`.

## Integration Points
Sits between IIO trigger dispatch and event delivery for devices that report events rather than buffered samples.

## Risks
This tiny header only declares setup; correctness depends on the implementation and on the caller pairing trigger semantics with event codes correctly.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
