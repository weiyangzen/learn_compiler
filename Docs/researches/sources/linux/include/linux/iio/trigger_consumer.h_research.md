# Research: sources/linux/include/linux/iio/trigger_consumer.h

## Purpose
Declares the consumer-side poll-function API used by IIO devices attached to triggers.

## Important APIs/Data Structures
`struct iio_poll_func` stores trigger top-half/thread handlers, timestamp, IRQ number, name, and attached device. `iio_alloc_pollfunc()`, `iio_dealloc_pollfunc()`, `iio_pollfunc_store_time()`, and `iio_trigger_notify_done()` manage poll callbacks and completion.

Structures: `struct iio_dev`, `struct iio_trigger`, `struct iio_poll_func`.
Representative macros/constants: `__LINUX_IIO_TRIGGER_CONSUMER_H__`.
Representative prototypes/inlines: `irqreturn_t (*h)(int irq, void *p);`; `irqreturn_t (*thread)(int irq, void *p);`; `void iio_dealloc_pollfunc(struct iio_poll_func *pf);`; `irqreturn_t iio_pollfunc_store_time(int irq, void *p);`; `void iio_trigger_notify_done(struct iio_trigger *trig);`.

## Control Flow
A driver allocates a poll function for its triggered buffer; the top half may timestamp; the threaded handler reads samples; completion notifies the trigger.

## Dependencies
- Direct includes: `linux/interrupt.h`, `linux/types.h`.

## Integration Points
Used by `triggered_buffer.h`, trigger providers, and drivers that collect samples on external or internal data-ready events.

## Risks
Forgetting `iio_trigger_notify_done()` or using a sleeping top half can stall trigger dispatch. Timestamp storage depends on the poll function object remaining valid.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
