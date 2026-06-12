# Research: sources/linux/drivers/power/supply/cros_peripheral_charger.c

## Purpose
Registers one battery-like power supply per ChromeOS EC peripheral charging port. It reports the charge state, charge type, capacity, and device scope for peripherals charged by the embedded controller.

## Important APIs/Data Structures
`struct charger_data` holds EC device pointers, registered port count, per-port state, and an EC event notifier. `struct port_data` owns the per-port power-supply descriptor, cached status, battery percentage, charge type, and last-update timestamp. The properties are status, charge type, capacity, and scope.

## Control Flow
`cros_pchg_probe()` allocates charger state, asks the EC for peripheral charge port count, verifies `EC_CMD_PCHG` version 1, allocates each `port_data`, and registers supplies named `peripheral0`, `peripheral1`, and so on. `cros_pchg_get_prop()` refreshes dynamic data through `cros_pchg_get_port_status()` with a 500 ms cache window. EC MKBP peripheral charge events are filtered in `cros_ec_notify()` and cause all ports to refresh immediately through `cros_pchg_event()`.

## Dependencies
Uses ChromeOS EC command transfer APIs, MKBP event data, notifier chains, unaligned little-endian helpers, platform devices, and the power-supply core.

## Integration Points
Runs below a ChromeOS EC platform device with id `"cros-ec-pchg"`. It exposes each EC peripheral charging port as a `POWER_SUPPLY_TYPE_BATTERY` scoped to `POWER_SUPPLY_SCOPE_DEVICE`.

## Risks
The EC event path assumes event payload size and type exactly match PCHG host events. Capacity and status are cached, so polling inside the 500 ms window returns old values. Probe treats no ports as normal and returns `-ENODEV`, which is expected on systems with the driver built in but no feature support.

## Test/Build Signals
Build hooks are `module_platform_driver()` and platform device table registration. Runtime signals include per-port supplies appearing, EC command-version rejection, `power_supply_changed()` on state or capacity changes, and resume syncing all ports in `cros_pchg_resume()`.
