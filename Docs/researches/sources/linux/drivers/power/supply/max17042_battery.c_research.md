# Research: sources/linux/drivers/power/supply/max17042_battery.c

## Purpose

This driver exposes Maxim MAX17042-family fuel gauges as Linux `power_supply` battery devices. It supports multiple related chips, including MAX17042, MAX17047, MAX17050, MAX17055, MAX77759 fuel gauge mode, and MFD-created platform instances such as MAX77705/MAX77849 battery children. It reports voltage, capacity, temperature, charge counters, time estimates, current when current sensing is available, and battery health.

## Important APIs and Data Structures

`struct max17042_chip` is the runtime state: device, regmap, registered battery power supply, chip type, platform data, asynchronous init work, IRQ number, and task period. The exposed property list is `max17042_battery_props`; `max17042_no_current_sense_psy_desc` hides current properties when the board lacks a sense resistor.

Core callbacks are `max17042_get_property()`, `max17042_set_property()`, and `max17042_property_is_writeable()`. Helpers convert gauge registers into power-supply units: voltage uses VCELL-style scaling, temperature uses signed 1/256 C units, charge/current uses sense-resistor scaling, and time uses MAX170xx time register scaling. Initialization helpers program model data, config data, capacity registers, POR overrides, and SOC alert thresholds.

## Control Flow

Probe is shared by I2C and platform devices through `max17042_probe()`. It validates SMBus word support, allocates state, creates a regmap, chooses platform/OF/default data, applies initial platform register writes, configures voltage-only mode if current sense is disabled, registers the battery, optionally requests a threaded alert IRQ, and schedules POR initialization work if the status register still has the POR bit set.

`max17042_init_worker()` performs the expensive gauge model initialization asynchronously and then marks `init_complete`; property reads return `-EAGAIN` until that flag is set. The IRQ handler reads and clears status alerts, reprograms 1 percent SOC thresholds when SOC min/max triggers fire, and calls `power_supply_changed()`. PM suspend disables and wake-enables the IRQ; resume restores it and reprograms SOC thresholds.

## Dependencies

The driver depends on I2C/SMBus word transactions, regmap, the power_supply class, optional OF/ACPI matching, optional platform-device registration for MFD children, and `linux/power/max17042_battery.h` for register and platform-data definitions. MAX77759 uses a restricted regmap access table and no cache. Board data can come from DT properties such as `shunt-resistor-micro-ohms`, `maxim,cold-temp`, `maxim,over-heat-temp`, `maxim,dead-volt`, and `maxim,over-volt`.

## Integration Points

It integrates with external supplies through `power_supply_am_i_supplied()` and `external_power_changed = power_supply_changed`. It can be instantiated directly as an I2C client, by ACPI, by OF, or as a platform child below an MFD I2C device. IRQ alert support provides event-driven SOC/status updates; without IRQ the SOC alert threshold is disabled.

## Risks

Gauge initialization is hardware-sensitive: bad model data, register-lock sequencing, or insufficient POR delays can produce invalid capacity reporting. Current and charge units depend on a correct sense resistor; a missing value falls back to the default resistor. Voltage-only mode intentionally disables current properties, so consumers must tolerate absent current readings. Several error paths in initialization helper writes ignore individual regmap failures, so a partially programmed gauge is possible if hardware communication is flaky.

## Test and Build Signals

Build coverage requires `CONFIG_POWER_SUPPLY`, I2C, regmap, and optional OF/ACPI/PM paths. Useful runtime signals are successful power-supply registration as `max170xx_battery`, property reads no longer returning `-EAGAIN`, correct hiding of current properties on voltage-only boards, IRQ-driven `power_supply_changed()` events, and suspend/resume IRQ wake behavior. Hardware validation should compare reported voltage, temperature, SOC, current, and time-to-empty/full against known register values and board sense-resistor data.
