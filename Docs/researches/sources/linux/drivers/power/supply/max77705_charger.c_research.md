# Research: sources/linux/drivers/power/supply/max77705_charger.c

## Purpose

This I2C driver supports the MAX77705 charger/power-supply block. It registers a USB power_supply, initializes charger configuration from battery information, manages charger and AICL interrupts through regmap-irq, and exposes writable current-limit properties.

## Important APIs and Data Structures

Runtime state is `struct max77705_charger_data`, defined in the included charger header. The driver uses `max77705_chg_regmap_config` for an 8-bit charger regmap rooted at `MAX77705_CHG_REG_BASE`, `max77705_charger_irq_chip` for charger interrupt lines, and `max77705_reg_field[]` from the private/header definitions for field-level access.

Power-supply callbacks are `max77705_chg_get_property()`, `max77705_set_property()`, and `max77705_property_is_writeable()`. Helpers decode online state, battery presence, status, charge type, VBUS/battery health, input current, charge current, and float voltage. `max77705_charger_initialize()` programs protected charger settings, watchdog, top-off behavior, mode, OTG limits, voltage thresholds, and battery-derived float voltage.

## Control Flow

Probe allocates state, duplicates the regmap IRQ chip descriptor to attach driver data, initializes the I2C regmap, allocates all regmap fields, registers the USB power_supply, attaches a regmap IRQ chip to the I2C IRQ, creates an ordered workqueue and CHGIN work item, initializes the charger IC, requests CHGIN and AICL threaded IRQs, enables charging, and registers a devm cleanup action to disable charging.

CHGIN IRQ queues work that calls `power_supply_changed()`. AICL IRQ loops, reducing the CHGIN current-limit field until the AICL interrupt status indicates completion. Property setters clamp/scale current values into hardware fields.

## Dependencies

The driver depends on I2C, regmap, regmap fields, regmap IRQ support, devm work helpers, the MAX77705 private and charger headers, battery-info support from the power_supply core, and an interrupt-capable I2C client.

## Integration Points

It binds by OF compatible `maxim,max77705-charger`. Battery configuration is read through `power_supply_get_battery_info()` after registering the charger power_supply. Interrupt integration is through virtual IRQs from `devm_regmap_add_irq_chip()`. Consumers can change `CONSTANT_CHARGE_CURRENT` and `INPUT_CURRENT_LIMIT`.

## Risks

Some helper functions ignore regmap read errors and continue using local values, so fault injection should verify behavior under I2C failures. `max77705_get_status()` returns a charge type value when charging is disabled, which is likely semantically wrong for a status property. AICL current reduction decrements the raw field without an explicit floor in the loop. Initialization depends on battery info; a missing voltage uses a 4.2 V fallback but other battery-info failures abort probe.

## Test and Build Signals

Build requires MAX77705 headers and regmap-irq support. Runtime validation should check regmap-field allocation for all fields, IRQ virtual mappings, charger enable/disable cleanup, battery-info handling, AICL current-limit reduction, and power_supply property reads/writes with known register encodings.
