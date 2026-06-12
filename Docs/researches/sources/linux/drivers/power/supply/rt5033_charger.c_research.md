# Research: sources/linux/drivers/power/supply/rt5033_charger.c

## Purpose

This file implements the Richtek RT5033 charger driver. It configures precharge, fast-charge, constant-voltage, and end-of-charge parameters from battery info, exposes charger status/type/current/voltage/model/manufacturer/online properties, and reacts to extcon connector events by switching between charging, SDP MIVR-limited charging, disconnect, and OTG boost modes.

## Important APIs/Data Structures

- `struct rt5033_charger_data` stores parsed battery-charge limits from power-supply battery info.
- `struct rt5033_charger` stores the parent regmap, power supply, extcon device/notifier/work, lock, online/OTG/MIVR state flags, and cached constant-voltage selector.
- `rt5033_charger_reg_init()` enables termination, disables MIVR by default, and calls precharge, fast-charge, and constant-charge initialization helpers.
- `rt5033_charger_extcon_work()` is the connector-event state machine.
- `rt5033_charger_desc` registers the `rt5033-charger` USB supply.

## Control Flow

`rt5033_charger_probe()` allocates state, obtains the parent RT5033 regmap, initializes locking, registers the USB charger power supply, reads battery info through `rt5033_charger_dt_init()`, programs charger registers through `rt5033_charger_reg_init()`, and optionally registers an extcon notifier using the `richtek,usb-connector` phandle.

Initialization validates each battery-info value against RT5033-supported ranges before converting it to register selectors. It programs precharge upper voltage/current, fast charge current, constant voltage, end-of-charge current, input current regulation, and termination enable.

Extcon notifications schedule work. The worker scans extcon states from `EXTCON_USB_HOST` through `EXTCON_CHG_USB_PD`, waits 100 ms for hardware readiness, then selects one of four paths: SDP enables MIVR and charging, charger-like connectors enable charging, USB host enables OTG boost, and no recognized connector disconnects and clears OTG/MIVR/online state. Each path notifies the power supply.

Property reads map hardware status/type registers and cached state into power-supply values. There are no power-supply property setters.

## Dependencies

- Parent RT5033 MFD regmap and register definitions from `linux/mfd/rt5033-private.h`.
- Power-supply battery info with precharge current, precharge voltage, constant charge current/voltage, and termination current.
- Optional extcon provider found through `richtek,usb-connector`.
- Platform device ID or OF compatible `richtek,rt5033-charger`.
- Devm work autocancel support and mutex support.

## Integration Points

- Registers a `POWER_SUPPLY_TYPE_USB` supply named `rt5033-charger`.
- Uses the parent MFD regmap instead of creating a new I2C regmap.
- Integrates with extcon for cable/role detection, including host-mode OTG boost.
- Shares system-level charger status with `rt5033_battery.c` through power-supply supplier relationships.

## Risks

- `rt5033_charger_dt_init()` obtains battery info but does not call `power_supply_put_battery_info()`, so ownership expectations should be checked against the power-supply core version.
- Extcon is optional; without it, probe succeeds but online/OTG state transitions are not driven.
- `of_get_parent(np_conn)` is called even if `of_parse_phandle()` returns NULL, so malformed or missing `richtek,usb-connector` firmware data may need careful testing.
- Several status reads ignore `regmap_read()` return values and can report misleading defaults on bus errors.
- The worker scans extcon connector enum values as a numeric range, which assumes the extcon IDs in that interval are meaningful and ordered for this use.

## Test/Build Signals

- Build should cover RT5033 MFD definitions, extcon notifier APIs, power-supply battery info, and devm work helpers.
- Probe tests should cover missing/invalid battery info, out-of-range charge parameters, absent extcon device, and parent regmap availability.
- Runtime tests should simulate SDP, DCP/CDP, USB host, and disconnect extcon events; verify MIVR enable/disable, OTG voltage selector restore, online status, and charger status/type properties.
