# Research: sources/linux/drivers/acpi/hed.c

## Purpose
This is the ACPI Hardware Error Device driver for `PNP0C33`. Its job is narrow: receive SCI-based HED notifications and rebroadcast them to in-kernel listeners interested in corrected hardware errors.

## Important APIs/Data Structures
- `register_acpi_hed_notifier()` and `unregister_acpi_hed_notifier()` expose a blocking notifier chain.
- `hed_handle` tracks the singleton HED ACPI handle.
- `acpi_hed_notify()` is the ACPI notify callback that fans out events to the notifier chain.
- `acpi_hed_probe()` and `acpi_hed_remove()` manage notify-handler installation.

## Control Flow
- Probe looks up the ACPI companion, enforces a single-device policy, stores its handle, and installs an `ACPI_DEVICE_NOTIFY` handler.
- When firmware raises a HED SCI, `acpi_hed_notify()` invokes all registered blocking notifiers.
- Removal unregisters the notify handler and clears the singleton handle.
- Driver registration happens at `subsys_initcall` time.

## Dependencies
- ACPI platform-device enumeration.
- Blocking notifier chains.
- ACPICA device notify handler installation helpers.
- `<acpi/hed.h>` for external declarations.

## Integration Points
- HEST Generic Hardware Error Source implementations using SCI notification can subscribe through the exported notifier registration functions.
- The driver acts as the bridge between firmware HED notifications and the rest of the Linux hardware-error stack.

## Risks
- Only one HED is supported; additional matching devices are rejected.
- The notify callback ignores the ACPI event code and passes `NULL` payload to listeners, so consumers must interpret notification as a generic wakeup to inspect platform error state elsewhere.

## Test/Build Signals
- Build success requires the HED header/API contract.
- Runtime evidence is successful probe on `PNP0C33` and notifier callbacks firing when firmware generates HED SCI events.
