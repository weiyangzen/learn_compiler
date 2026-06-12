# Research: sources/linux/drivers/power/supply/max77693_charger.c

## Purpose

This platform driver manages the charger block in the MAX77693 MFD. It exposes charger state through a battery-type power_supply, initializes safe charger defaults from device-tree or defaults, and provides sysfs controls for fast-charge and top-off timers/currents.

## Important APIs and Data Structures

`struct max77693_charger` stores the child device, parent `struct max77693_dev`, registered power_supply, and DT/default configuration values. `max77693_charger_props` exposes status, charge type, health, presence, online, input current limit, fast charge current, model, and manufacturer.

Status helpers decode `CHG_DETAILS_01`, `CHG_INT_OK`, `CHG_CNFG_09`, and `CHG_CNFG_02`. Setter helpers program constant voltage, minimum system voltage, thermal regulation temperature, battery overcurrent, and charge-input threshold voltage. Sysfs attributes are `fast_charge_timer`, `top_off_threshold_current`, and `top_off_timer`.

## Control Flow

Probe allocates state from the platform child, retrieves the parent MFD state, reads DT values through `max77693_dt_init()`, calls `max77693_reg_init()` to unlock protected registers and program timers/thresholds, creates the sysfs attributes, and registers the power_supply. Remove deletes the sysfs attributes.

Property reads are pure register reads and mapping logic. Register initialization validates all configured values and fails probe if a value cannot be represented by the hardware encoding.

## Dependencies

The driver depends on the MAX77693 MFD core and register definitions, regmap, platform device matching, OF for optional charger configuration, and the power_supply class. It uses manual `device_create_file()`/`device_remove_file()` rather than devm attribute groups.

## Integration Points

It binds to platform ID `max77693-charger` below the MAX77693 MFD. DT properties with `maxim,*` names tune voltage/current/thermal thresholds. User space can observe charger state through standard power_supply attributes and tune selected timer/current parameters through device sysfs files.

## Risks

The field name `batttery_overcurrent` is misspelled throughout but internally consistent. Sysfs file creation is manual, so cleanup correctness matters on partial probe failures. Some current conversions use approximate steps such as 33.3 mA. The power_supply type is `BATTERY` even though the descriptor reports charger properties, which may surprise generic consumers.

## Test and Build Signals

Build requires the MAX77693 MFD headers and power_supply support. Runtime checks should verify protected-register unlock succeeds, invalid DT values reject probe, sysfs attributes appear and round inputs as documented, and property mappings match known register fields. Error-path testing should cover failure after one or two sysfs files have been created.
