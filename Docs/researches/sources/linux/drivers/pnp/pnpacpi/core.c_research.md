# Research: sources/linux/drivers/pnp/pnpacpi/core.c

## Purpose
This file enumerates ACPI devices that look like PNP devices and registers them with the PNP core. It implements PNP protocol callbacks using ACPI resource and power-control methods.

## Important APIs/data structures
- `pnpacpi_protocol` provides `get`, `set`, `disable`, and sleep callbacks when `CONFIG_ACPI_SLEEP` is enabled.
- `ispnpidacpi()` validates seven-character ACPI/PNP hardware IDs.
- `pnpacpi_get_resources()` calls `_CRS` parsing; `pnpacpi_set_resources()` builds/encodes `_SRS` resources and powers the ACPI device to D0; `pnpacpi_disable_resources()` powers down and evaluates `_DIS`.
- `pnpacpi_add_device()` creates `struct pnp_dev` objects from ACPI device objects.
- `pnpacpi_init()` registers the protocol and walks ACPI namespace devices.

## Control flow
At `fs_initcall`, initialization skips if ACPI or pnpacpi is disabled, registers the protocol, then calls `acpi_get_devices()` to visit devices. Each ACPI PNP device must have `_CRS`, a valid PNP ID, and present status. The add path allocates a PNP device, attaches the ACPI companion, sets capabilities based on `_SRS`, dynamic status, removability, and `_DIS`, parses active resources and resource options, adds compatible IDs, and registers the device. Sleep callbacks set wakeup and ACPI power states around PNP bus suspend/resume.

## Dependencies
The file depends on ACPI core APIs, ACPI device status/IDs, PNP core helpers, and parser functions from `pnpacpi.h`. Sleep handling depends on `CONFIG_ACPI_SLEEP`.

## Integration points
ACPI PNP devices appear on the PNP bus and can bind to normal PNP drivers. Resource conversion is delegated to `rsparser.c`. Successful enumeration sets `pnp_platform_devices = 1`, which affects other legacy platform probing.

## Risks
Devices already bound to physical nodes are skipped to avoid duplicate enumeration. Write capability is only granted when ACPI status is dynamic and `_SRS` exists; incorrect capability detection can expose unsafe writes or prevent configuration. `_DIS` failures other than not-found return errors after power-state attempts.

## Test/build signals
Runtime logs should show `PnP ACPI init` and the number of found devices. PNP devices should have ACPI companions, IDs from ACPI hardware ID lists, and resource state matching `_CRS`. Boot parameter `pnpacpi=off` should disable enumeration.
