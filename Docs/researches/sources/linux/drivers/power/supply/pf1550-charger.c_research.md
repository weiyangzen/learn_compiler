# Research: sources/linux/drivers/power/supply/pf1550-charger.c

## Purpose
This file implements the NXP PF1550 charger driver. It registers separate mains charger and battery power_supply devices, translates PF1550 charger/battery/VBUS sense registers into power_supply properties, programs safe charger defaults, and handles charger-related interrupts through delayed work.

## Important APIs/Data Structures
`struct pf1550_charger` holds the device, parent PF1550 data/regmap, charger and battery power_supply handles, delayed work items for VBUS/charger/battery sense, IRQ numbers, and configured voltage/current-related policy values. `pf1550_charger_desc` and `pf1550_battery_desc` define the two power_supply devices.

Register translators include `pf1550_get_charger_state`, `pf1550_get_charge_type`, `pf1550_get_battery_health`, `pf1550_get_present`, and `pf1550_get_online`. Configuration helpers include `pf1550_set_constant_volt`, `pf1550_set_min_system_volt`, `pf1550_set_thermal_regulation_temp`, `pf1550_dt_parse_dev_info`, and `pf1550_reg_init`.

## Control Flow
Probe allocates state, validates the parent regmap, initializes delayed work items, registers the charger and battery power supplies, requests five platform IRQs with one threaded handler, parses device properties and monitored battery information, then initializes PF1550 charger registers.

Property reads share `pf1550_charger_get_property()` for both supplies. Charger-specific `ONLINE` reads VBUS validity; battery-specific status, charge type, health, and present values are derived from charger and battery sense registers. Model and manufacturer return static strings.

IRQ handling identifies which virtual IRQ fired, logs BAT2SYS overcurrent or thermal interrupts, and schedules delayed work for battery, charger, or VBUS sense changes. Work functions read the relevant sense register, log decoded state, and notify the affected power_supply on VBUS attach/detach.

## Dependencies
The driver depends on the PF1550 MFD parent and `<linux/mfd/pf1550.h>` register definitions, a parent regmap, platform IRQs, power_supply, device properties, monitored battery data via `power_supply_get_battery_info`, and `devm_delayed_work_autocancel`.

## Integration Points
The charger is exposed as `pf1550-charger` of type mains and the battery as `pf1550-battery` of type battery. Battery design information can come from a `monitored-battery` node. Interrupts from the PF1550 parent feed delayed work, and `power_supply_changed()` informs userspace of VBUS-related changes.

## Risks
The charger and battery descriptors use one get_property function, so unsupported properties rely on each descriptor's property list to avoid invalid queries. `pf1550_reg_init()` turns the charger on when `power_supply_get_battery_info()` fails; this is a policy-sensitive path because missing battery metadata is treated as permission to enable charging with defaults. Supported constant voltage, minimum system voltage, and thermal regulation values are narrow and return probe errors if device-tree values are outside the enumerated hardware set. IRQ index ordering must match PF1550 charger IRQ definitions.

## Test/Build Signals
Build with PF1550 MFD and power_supply support. Runtime signals include both power_supply devices appearing, configured BATT_REG and THM_REG values in regmap, all five IRQs requested, VBUS attach/detach causing charger or battery change events, readable status/health/present properties, and correct fallback/default behavior when monitored battery data is absent.
