# Research: sources/linux/drivers/iio/iio_core.h

## Purpose
This private IIO core header declares internal device, sysfs, buffer, event, and ioctl helpers used by the Industrial I/O core implementation rather than by normal device drivers.

## Important APIs/Data Structures
- `iio_device_type` identifies IIO devices at the driver core layer.
- `struct iio_dev_buffer_pair` links an IIO device to one buffer.
- `struct iio_ioctl_handler` registers per-device ioctl handlers and returns `IIO_IOCTL_UNHANDLED` when not consumed.
- Internal helpers include channel devattr creation/freeing, sysfs group registration, value formatting, buffer file-operation wrappers, buffer teardown/wakeup, and eventset registration.

## Control Flow
The header has conditional control surfaces. With `CONFIG_IIO_BUFFER`, real buffer poll/read/write wrappers and buffer allocation functions are declared. Without buffer support, file-operation addresses become `NULL` and buffer lifecycle helpers compile to no-ops. Eventset helpers are always declared.

## Dependencies
Uses Linux device, kernel, list, file, poll, and IIO type declarations. It depends on config symbols such as `CONFIG_IIO_BUFFER` to expose buffer internals.

## Integration Points
Included by IIO core source files that build device file operations, sysfs attributes, buffer masks, and event interfaces. Driver-facing code should use public IIO headers instead.

## Risks
Because this is an internal contract, signature or semantic changes can break multiple IIO core compilation units. No-op buffer stubs must preserve behavior expected by non-buffer builds.

## Test/Build Signals
Build coverage should include `CONFIG_IIO_BUFFER=y` and `CONFIG_IIO_BUFFER=n` configurations. Compile-time users validate helper signatures; runtime signals come from IIO registration, buffer allocation, and event interface setup paths.
