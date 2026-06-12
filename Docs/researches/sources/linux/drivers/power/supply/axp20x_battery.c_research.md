# Research: sources/linux/drivers/power/supply/axp20x_battery.c

## Purpose

This file implements a battery power-supply driver for several X-Powers PMIC battery chargers and fuel-gauge blocks: AXP209, AXP221, AXP717, and AXP813. It exposes battery presence, charge status, health, voltage, current, capacity, charge-current limits, voltage limits, and selected charge control through the Linux power-supply framework. The driver is variant-driven: older AXP20x/22x/813 chips share a descriptor and property implementation, while AXP717 uses separate register definitions and a dedicated property path.

## Important APIs and Data Structures

- `struct axp20x_batt_ps` holds runtime state: parent regmap, registered battery supply, IIO channels for voltage/charge/discharge current, maximum constant charge current, variant data, and an AXP717 thermistor-disable flag.
- `struct axp_data` captures variant-specific charge-current scale/offset, charge-current register and mask, whether fuel-gauge validity is checked, the `power_supply_desc`, max-voltage handlers, IIO setup, and battery-info application.
- `axp20x_battery_get_prop()` implements the common AXP209/AXP221/AXP813 property reads.
- `axp717_battery_get_prop()` implements AXP717-specific reads, including different status, presence, fault, and current registers.
- `axp20x_battery_set_prop()` and `axp717_battery_set_prop()` implement writable charging status, voltage limit, and charge-current controls.
- `axp209_set_battery_info()` and `axp717_set_battery_info()` apply firmware battery metadata to charger configuration.

## Control Flow

Probe verifies the child node is available, allocates state, stores the parent regmap, obtains variant data from the OF match table, and configures required IIO channels through the variant callback. It registers the battery power supply, then asks the power-supply core for battery information. If firmware provides battery info, the variant callback applies voltage-min, voltage-max, constant-charge-current, and AXP717 thermistor policy. Finally it reads the current constant-charge-current setting into `max_ccc`, ensuring the maximum has a valid fallback.

Common property reads combine PMIC status registers and IIO values. `PRESENT` and `ONLINE` read the PMIC operation-mode battery-present bit. `STATUS` first checks the charging bit, then uses discharge current to distinguish discharging, full, and not-charging. `CAPACITY` reads the fuel-gauge result and optionally validates the AXP22X/AXP813 fuel-gauge-valid bit. Current is signed by charging direction: charge current is positive and discharge current is negative. Voltage and current IIO processed values are scaled to power-supply units.

AXP717 uses different registers and field encodings. Status is decoded from `AXP717_PMU_STATUS_2`; health reads and clears latched `AXP717_PMU_FAULT` battery fault bits; capacity returns `-ENODEV` when no battery is present. AXP717 current reporting intentionally exposes a raw charge-current-derived value because the datasheet offset is unknown.

## Dependencies

The driver depends on the AXP20x MFD regmap, OF matching, IIO channels, power-supply battery-info helpers, and Linux bitfield helpers. Register constants are supplied by `<linux/mfd/axp20x.h>`. Battery metadata is expected through firmware nodes consumable by `power_supply_get_battery_info()`.

## Integration Points

Device-tree compatibles are `x-powers,axp209-battery-power-supply`, `x-powers,axp221-battery-power-supply`, `x-powers,axp717-battery-power-supply`, and `x-powers,axp813-battery-power-supply`. Older variants need IIO channels `batt_v`, `batt_chrg_i`, and `batt_dischrg_i`; AXP717 needs `batt_v` and `batt_chrg_i`. The registered supply name is `axp20x-battery` for all descriptors. Firmware battery info controls initial charge current and voltage thresholds, and the AXP717-specific `x-powers,no-thermistor` property can disable the TS pin.

## Risks

The code is hardware-policy sensitive: it rejects higher voltage settings that the silicon may support because they are unsafe for common lithium batteries. Changing these guards can create battery safety risk. AXP717 current reporting has a documented unknown offset, so consumers should not treat it as calibrated. `axp20x_set_max_constant_charge_current()` can raise the software maximum with only a warning, leaving battery safety dependent on caller policy. The common final probe read uses `axp20x_get_constant_charge_current()` even for AXP717 data, which is worth checking if extending this path because AXP717 has its own getter.

## Test and Build Signals

Build signals include successful compilation with power-supply, IIO, regmap, OF, and bitfield helpers. Probe should defer when required IIO providers are not ready. Runtime tests should verify battery-info application, sysfs property unit scaling, charge enable/disable through `status`, legal and illegal voltage/current writes, fuel-gauge validity handling on AXP22X/AXP813, AXP717 fault read-and-clear behavior, and no-battery capacity behavior differences between common variants and AXP717.
