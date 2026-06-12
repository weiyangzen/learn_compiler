# Research: sources/linux/drivers/usb/core/usb-acpi.c

## Purpose
`usb-acpi.c` is the USB/ACPI glue layer. It maps USB devices and ports to ACPI companion devices, reads ACPI port metadata for connect type and location, controls ACPI port power resources, evaluates USB-specific DSM data, and creates USB4 dependency links for tunneled USB3 devices.

## Important APIs/Data Structures
- `usb_acpi_power_manageable()` checks whether a hub port ACPI handle has power resources.
- `usb_acpi_port_lpm_incapable()` evaluates the USB controller DSM function that disables U1/U2 for a port.
- `usb_acpi_set_power_state()` sets a port ACPI power resource to D0 or D3cold.
- `usb_acpi_bus` registers ACPI matching for USB devices and USB ports.
- Companion lookup helpers map root hubs, non-root ports, embedded USB devices, and root-hub children.
- `USB_ACPI_LOCATION_VALID` marks firmware-derived port location values in `usb_port->location`.

## Control Flow
Power helpers derive a one-based port number, get the hub-port ACPI handle, and call ACPI power or DSM APIs. Companion discovery branches by object type: root hubs map through the HCD firmware device, non-root USB devices share their parent port's companion, and USB ports find children under the hub/root-hub ACPI device by `_ADR`. For ports, `_PLD` and `_UPC` are evaluated to set `location` and `connect_type`. Registration installs an `acpi_bus_type` whose match function accepts USB devices and USB ports.

USB4 devlink setup applies only to tunneled SuperSpeed-or-better devices connected to a roothub. It finds a `usb4-host-interface` fwnode reference on the port and adds a runtime-PM-aware device link from the USB device to the USB4 host interface.

## Dependencies
- ACPI APIs for companions, `_ADR` child lookup, power resources, `_DSM`, `_UPC`, and `_PLD`.
- USB hub internals from `"hub.h"` for port lookup and hub-device mapping.
- HCD helpers for raw root-hub port numbering and firmware sysdev mapping.
- Device links and firmware-node reference APIs.

## Integration Points
- `port.c` uses `usb_acpi_power_manageable()` to decide whether port poweroff policy can be exposed.
- Hub/power code can call `usb_acpi_set_power_state()` and `usb_acpi_port_lpm_incapable()`.
- Device-core ACPI companion lookup calls through `usb_acpi_bus` after `usb_acpi_register()`.
- Port peer matching in `port.c` can use ACPI-derived `location`.

## Risks
- ACPI hierarchy assumptions are platform-sensitive; missing or malformed `_ADR`, `_UPC`, or `_PLD` data leaves companions or connect types unset.
- `usb_acpi_port_lpm_incapable()` returns negative errors for absence and `1` for disable-U1/U2, so callers must distinguish error from incapability.
- Incorrect USB4 device links can affect runtime-PM ordering; the code only links when firmware supplies a valid reference.
- Port power changes through ACPI require callers to check manageability first.

## Test/Build Signals
- Requires ACPI-enabled builds for the meaningful paths.
- Validate on systems with ACPI-described root hubs, embedded USB devices, power-managed ports, USB3 LPM DSM data, and USB4-tunneled USB3 devices.
