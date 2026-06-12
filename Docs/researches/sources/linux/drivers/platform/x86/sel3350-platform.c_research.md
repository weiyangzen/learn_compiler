# Research: sources/linux/drivers/platform/x86/sel3350-platform.c

## Purpose
This driver provides platform support for SEL-3350 computers using the b2093 mainboard. It maps SoC GPIOs into standard Linux LED and power-supply devices for auxiliary/status LEDs and redundant power-supply status.

## Important APIs/Data Structures
`sel3350_leds` and `sel3350_leds_pdata` describe ten GPIO LEDs. Two `gpiod_lookup_table` objects map Broxton GPIO communities to LED GPIOs and power-supply detect/good signals. `struct sel3350_power_cfg_data` stores GPIO descriptors for a single PSU, and `struct sel3350_data` tracks child devices and power supplies.

## Control Flow
The ACPI platform driver binds to `SEL0003`. Probe allocates state, installs GPIO lookup tables, registers a `leds-gpio` platform device, obtains four GPIO descriptors, and registers two managed mains power supplies. Remove unregisters the LED platform device and lookup tables.

## Dependencies
The file depends on ACPI enumeration, Broxton pinctrl GPIO naming, GPIO lookup tables, `leds-gpio`, and the power-supply subsystem.

## Integration Points
LEDs are exposed through the LED class with names such as `sel:green:aux1` and `sel:red:alarm`. Power supplies `sel_ps_a` and `sel_ps_b` expose `HEALTH`, `PRESENT`, and `ONLINE` from GPIO states.

## Risks
GPIO lookup names are tied to Broxton ACPI device IDs and line numbers. The power-supply logic treats active-low GPIOs through lookup flags, so polarity errors would invert health/present/online state. Probe error cleanup must remove lookup tables to avoid stale global mappings.

## Test/Build Signals
Build requires ACPI, GPIO, LED, and power-supply support. Runtime signs include a `sel3350-platform` ACPI bind, ten `leds-gpio` LEDs, and two mains power-supply devices reporting GPIO-backed status.
