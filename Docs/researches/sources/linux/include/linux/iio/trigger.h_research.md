# Research: sources/linux/include/linux/iio/trigger.h

## Purpose
Defines the IIO trigger object model, trigger operations, allocation, registration, polling, and validation APIs.

## Important APIs/Data Structures
`struct iio_trigger_ops` supplies owner, set/get state, validate device, and reenable hooks. `struct iio_trigger` stores ops, device, poll functions, IRQ accounting, sub-IRQs, attached device state, and private data helpers. APIs allocate/free, register/unregister, poll, set immutable triggers, and validate own-device trigger use.

Structures: `struct iio_subirq`, `struct iio_dev`, `struct iio_trigger`, `struct iio_trigger_ops`.
Representative macros/constants: `_IIO_TRIGGER_H_`, `iio_trigger_alloc`.
Representative prototypes/inlines: `int (*set_trigger_state)(struct iio_trigger *trig, bool state);`; `void (*reenable)(struct iio_trigger *trig);`; `unsigned long pool[BITS_TO_LONGS(CONFIG_IIO_CONSUMERS_PER_TRIGGER)];`; `return container_of(d, struct iio_trigger, dev);`; `module_put(trig->owner);`; `put_device(&trig->dev);`; `get_device(&trig->dev);`; `__module_get(trig->owner);`; `dev_set_drvdata(&trig->dev, data);`; `return dev_get_drvdata(&trig->dev);`.

## Control Flow
A provider allocates/registers a trigger; consumers attach poll functions; when the provider polls, the core dispatches sub-IRQs/poll functions and completion returns through `iio_trigger_notify_done()` from consumer-side code.

## Dependencies
- Direct includes: `linux/irq.h`, `linux/module.h`, `linux/atomic.h`.
- Configuration gates observed: `CONFIG_IIO_CONSUMERS_PER_TRIGGER`, `CONFIG_IIO_TRIGGER`.

## Integration Points
Connects trigger providers, triggered buffers, IIO devices, IRQ handling, and device model registration.

## Risks
Trigger lifetime spans providers and consumers. Incorrect use counts, missing notify-done calls, or wrong own-device validation can deadlock buffers or permit invalid trigger sharing.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
