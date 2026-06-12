# Research: sources/linux/drivers/power/supply/rt5033_battery.c

## Purpose

This file implements the Richtek RT5033 fuel-gauge power-supply driver. It exposes battery voltage, average voltage, open-circuit voltage, presence, capacity, and status. Status is delegated to the supplying charger when available, while voltage/capacity/presence come from the fuel-gauge I2C register map.

## Important APIs/Data Structures

- `struct rt5033_battery` stores the I2C client, local regmap, and registered battery power supply.
- `rt5033_battery_regmap_config` defines an 8-bit register/8-bit value regmap over the RT5033 fuel-gauge register range.
- `rt5033_battery_get_watt_prop()` reads high/low voltage register pairs and converts the 12-bit value to microvolts.
- `rt5033_battery_get_status()` calls `power_supply_get_property_from_supplier()` to mirror the status of the supplying charger.
- `rt5033_battery_desc` registers the `rt5033-battery` supply.

## Control Flow

`rt5033_battery_probe()` verifies SMBus byte support, allocates state, creates the I2C regmap, stores client data, and registers the battery power supply with firmware node and driver data.

Property reads are direct. Voltage properties select the appropriate high/low register pair, capacity reads `RT5033_FUEL_REG_SOC_H`, presence reads `RT5033_FUEL_REG_CONFIG_L`, and status requests the supplier's `STATUS` property, falling back to `UNKNOWN` if no supplier answers.

There are no interrupts, delayed work items, or writable properties in this file.

## Dependencies

- I2C adapter with `I2C_FUNC_SMBUS_BYTE`.
- RT5033 register definitions from `linux/mfd/rt5033-private.h`.
- Power-supply framework supplier relationships for meaningful battery status.
- OF compatible `richtek,rt5033-battery` or I2C ID `rt5033-battery`.

## Integration Points

- The driver is an I2C client for the RT5033 fuel-gauge address, separate from the RT5033 charger platform driver.
- Battery `STATUS` integrates with the charger through power-supply supplier lookup rather than by reading a local fuel-gauge status register.
- Firmware node passed to power-supply registration allows the core to connect this battery to DT-described suppliers.

## Risks

- Most `regmap_read()` calls ignore return values; bus errors can result in zero or stale output without propagating failure.
- Capacity uses only the SOC high byte, so sub-percent precision from lower bits is not reported.
- Status depends on a supplier relationship being configured. Without a supplier, the battery reports `UNKNOWN`.
- No interrupt or polling path calls `power_supply_changed()`, so userspace updates depend on external notifications or polling.

## Test/Build Signals

- Build should cover I2C, regmap, power-supply, and RT5033 MFD private definitions.
- Probe tests should check failure on missing SMBus byte support and failed regmap/power-supply registration.
- Runtime tests should read each exposed property, verify voltage scaling from known register values, and confirm charger-supplier status propagation.
