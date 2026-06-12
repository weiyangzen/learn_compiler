# Research: sources/linux/drivers/iio/light/acpi-als.c

## Purpose
`acpi-als.c` provides an IIO platform driver for ACPI0008 ambient light sensors. It exposes illuminance through direct reads and a triggered buffer driven by ACPI notifications.

## Important APIs/data structures
- `struct acpi_als` stores the ACPI device, a lock, and the private IIO trigger.
- `acpi_als_channels` exposes one `IIO_LIGHT` channel with raw and processed compatibility attributes plus a soft timestamp.
- `acpi_als_read_value()` evaluates ACPI methods, currently `_ALI` for illuminance.
- `acpi_als_notify()` handles ACPI notify event `0x80` and polls the driver's own trigger when buffering is active.
- `acpi_als_trigger_handler()` reads `_ALI` and pushes a timestamped scan.
- `acpi_als_probe()` allocates the IIO device, trigger, triggered buffer, and ACPI notify handler.

## Control flow
Probe allocates the private state, configures the IIO light channel, registers a private trigger, sets it as the default trigger, configures a triggered buffer, registers the IIO device, and finally installs the ACPI notify callback. Direct reads validate that the requested mask is raw or processed and read `_ALI`. Notification flow checks that a buffer is enabled and using this trigger, then schedules the trigger handler. The handler serializes with `als->lock`, reads illuminance, fills the scan structure, supplies a timestamp if needed, pushes data to the buffer, and completes the trigger.

## Dependencies
The driver depends on ACPI evaluation and platform-device binding, IIO core, IIO triggers, triggered buffers, trigger consumers, and mutex locking. Its Kconfig entry selects IIO buffer, triggered-buffer, and kfifo support.

## Integration points
It binds to ACPI HID `ACPI0008`, registers as a platform driver, and exposes standard IIO sysfs and buffer interfaces. The ACPI firmware contract is through `_ALI` and notify event `ACPI_ALS_NOTIFY_ILLUMINANCE`.

## Risks
Only `_ALI` is implemented even though the ACPI0008 interface can report more properties. ACPI methods may fail or return values that do not fit expected sensor semantics. The notify handler only polls when the driver's own trigger is in use, so alternate trigger configurations will not be notification-driven. Notify handler installation occurs after IIO registration, and removal must unregister the ACPI callback to avoid callbacks into freed state.

## Test/build signals
Build signals are successful compilation with `CONFIG_ACPI_ALS`. Runtime signals include an `iio:device` for ACPI0008 hardware, valid `in_illuminance_raw` and processed reads, buffer samples after ACPI event `0x80`, and clean callback removal on driver unbind.
