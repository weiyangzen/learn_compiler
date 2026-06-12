# Research: sources/linux/drivers/iio/iio_core_trigger.h

## Purpose
This private IIO core header declares trigger-consumer registration and poll-function attach/detach helpers for IIO devices, with stubs for builds without trigger support.

## Important APIs/Data Structures
- `iio_device_register_trigger_consumer()` and `iio_device_unregister_trigger_consumer()` manage trigger consumer state for an `iio_dev`.
- `iio_trigger_attach_poll_func()` and `iio_trigger_detach_poll_func()` connect or disconnect an `iio_poll_func` from an `iio_trigger`.
- The fallback inline definitions provide no-op success semantics when `CONFIG_IIO_TRIGGER` is disabled.

## Control Flow
When trigger support is enabled, the implementation is external and this header only declares entry points. When disabled, registration, unregistration, attach, and detach complete without side effects, allowing trigger-agnostic core code to compile.

## Dependencies
Depends on IIO trigger and poll function types supplied by surrounding core includes. Its behavior is gated by `CONFIG_IIO_TRIGGER`.

## Integration Points
Used by IIO core registration and cleanup paths that need to support trigger consumers. It complements public trigger APIs used by individual drivers.

## Risks
The disabled-trigger stubs silently succeed; callers must not assume an actual trigger is available in non-trigger builds. The closing comment names `CONFIG_TRIGGER_CONSUMER`, while the preprocessor condition is `CONFIG_IIO_TRIGGER`, which can be confusing during maintenance.

## Test/Build Signals
Build both trigger-enabled and trigger-disabled configurations. Trigger-enabled runtime validation is via device registration, poll-function attach/detach, and cleanup without dangling trigger references.
