# Research: sources/linux/drivers/power/supply/lp8788-charger.c

## Purpose
This file implements the charger subdriver for the TI LP8788 MFD. It registers a mains charger supply and a battery supply, reads charger status registers and optional ADC channels, applies platform charging parameters, and handles LP8788 charger-related interrupts.

## Important APIs and Data Structures
`struct lp8788_charger` stores the parent `struct lp8788`, charger and battery supplies, a work item for charger events, optional IIO channels for battery voltage and temperature, mapped IRQs, IRQ count, and charger platform data.

`struct lp8788_chg_irq` maps MFD interrupt IDs to Linux virqs. Register constants cover charger state, input current, battery current, termination voltage, and EOC settings.

The charger supply exposes `ONLINE` and `CURRENT_MAX`. The battery supply exposes status, health, present, voltage, capacity, constant charge current, constant charge voltage max, and temperature.

## Control Flow
`lp8788_charger_probe()` gets parent MFD data, loads charger platform data, applies configured charger registers through `lp8788_update_charger_params()`, acquires optional IIO channels, registers both power supplies with charger sysfs attributes, and registers interrupt handlers.

Property getters read LP8788 registers and optional IIO channels. IRQ setup maps named platform IRQ resources through the parent irq domain. The threaded IRQ handler sends power-supply change notifications for charger-state events and schedules `charger_event` work for input-state changes when platform data provides a callback.

## Dependencies
The driver depends on the LP8788 MFD API, irq domains, platform IRQ resources, IIO consumers, workqueues, and power-supply class APIs.

## Integration Points
The platform driver name is `LP8788_DEV_CHARGER`, with module alias `"platform:lp8788-charger"`. Source-local registration uses `module_platform_driver(lp8788_charger_driver)`. The charger supply includes sysfs attributes `charger_status`, `eoc_time`, and `eoc_level`.

## Risks
Capacity calculation requires platform `max_vbatt_mv`; without it capacity returns an error. Optional IIO channels can be absent, making voltage/temperature properties fail. Several register reads do not check return values in simple getters. IRQ registration can partially map/request interrupts and must keep `num_irqs` within `LP8788_MAX_CHG_IRQS`.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, the platform alias, and module metadata. Runtime signals include successful registration of `"charger"` and `"main_batt"`, readable sysfs charger attributes, IRQ-triggered `power_supply_changed()` events, and valid ADC-backed voltage/temperature when platform channels exist. No file-local tests exist.
