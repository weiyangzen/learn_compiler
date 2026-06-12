# Research: sources/linux/drivers/power/supply/cros_usbpd-charger.c

## Purpose
Exposes ChromeOS EC USB PD and dedicated charger ports as power supplies. USB-C/PD ports report input limits, online state, USB type, model/manufacturer IDs, measured voltage/current, and power capability; an optional dedicated charger reports a smaller mains-style property set.

## Important APIs/Data Structures
`struct charger_data` tracks EC devices, USB PD port count, charger port count, registered supplies, and notifier. `struct port_data` stores a per-port descriptor, cached online/status/type/current/voltage/power values, discovery strings, and cache timestamp. Global `input_voltage_limit` and `input_current_limit` mirror EC external power limit state.

## Control Flow
Probe queries `EC_CMD_USB_PD_PORTS` and `EC_CMD_CHARGE_PORT_COUNT`, validates that at most one dedicated charger follows USB PD ports, registers each supply, and registers a USB PD notifier. Dynamic property reads refresh power information with a 500 ms throttle. USB PD power role and charger type are translated into Linux status and USB type. Writes to input current or voltage limit call `EC_CMD_EXTERNAL_POWER_LIMIT`.

## Dependencies
Depends on ChromeOS EC command transfer, ChromeOS USB PD notify API, platform devices, and power-supply USB type definitions.

## Integration Points
Registered supplies are named `CROS_USBPD_CHARGER%d` for PD ports and `CROS_DEDICATED_CHARGER` for the dedicated port. `external_power_changed` refreshes all registered ports. Platform id is `"cros-usbpd-charger"`.

## Risks
Input limit values are global to all ports, not per port. If MKBP/PD events are not supported, online detection relies on property polling and may lag. Discovery failures can leave manufacturer/model strings stale. Probe continues after an individual power-supply registration failure, so partial registration is possible.

## Test/Build Signals
Build uses `module_platform_driver()` and `MODULE_DEVICE_TABLE(platform, ...)`. Runtime checks should cover EC command absence, dedicated-port count validation, notifier-triggered `power_supply_changed()`, writable external power limits, resume cache invalidation, and unit conversion from mV/mA to uV/uA.
