# Research: sources/linux/include/linux/iio/triggered_buffer.h

## Purpose
Declares convenience helpers for attaching a standard triggered buffer to an IIO device.

## Important APIs/Data Structures
`iio_triggered_buffer_setup_ext()` and `devm_iio_triggered_buffer_setup_ext()` accept top-half/thread handlers, setup ops, attributes, and buffer direction. Macros provide default no-extra-attribute setup, and `iio_triggered_buffer_cleanup()` tears down non-devm instances.

Structures: `struct iio_dev`, `struct iio_dev_attr`, `struct iio_buffer_setup_ops`.
Representative macros/constants: `_LINUX_IIO_TRIGGERED_BUFFER_H_`, `iio_triggered_buffer_setup`, `devm_iio_triggered_buffer_setup`.
Representative prototypes/inlines: `void iio_triggered_buffer_cleanup(struct iio_dev *indio_dev);`.

## Control Flow
Probe calls setup after channel registration data is prepared; trigger callbacks push scan samples; remove calls cleanup unless devm owns it.

## Dependencies
- Direct includes: `linux/iio/buffer.h`, `linux/interrupt.h`.

## Integration Points
Combines IIO buffer setup, trigger consumer poll functions, and driver-specific scan handlers.

## Risks
The handler must produce data matching the enabled scan mask and buffer direction. Mixing devm and manual cleanup can double-free or leak buffer resources.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
