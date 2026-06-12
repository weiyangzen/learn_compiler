# Research: sources/linux/drivers/power/supply/lp8727_charger.c

## Purpose
This file implements an I2C charger driver for the TI/National LP8727 Micro/Mini USB IC with integrated charger detection. It exposes separate AC, USB, and battery power supplies and updates charger identity and charging parameters from interrupt-driven detection.

## Important APIs and Data Structures
`struct lp8727_chg` stores the I2C client, transfer mutex, power-supply handles, platform data, detected device ID, selected charge parameters, IRQ, delayed work, and debounce interval.

`enum lp8727_dev_id` represents detected charger/accessory type. `struct lp8727_psy` groups the AC, USB, and battery power supplies. Platform data may provide AC/USB charge parameters and battery callback functions for present, level, capacity, and temperature.

## Control Flow
`lp8727_probe()` checks SMBus block support, parses device-tree or platform data, allocates state, initializes the chip, registers power supplies, and sets up IRQ handling.

`lp8727_init_device()` clears interrupts and enables charge pump, ADC, ID detection, charger detection, and interrupts. The IRQ handler schedules delayed work after debounce. `lp8727_delayed_func()` reads interrupt registers, detects ID/VBUS, configures USB switch routing, re-enables charger detection, and notifies all three supplies.

`lp8727_charger_changed()` is the battery `external_power_changed` callback; when a charger is attached, it writes current/EOC settings from the selected platform charge parameter.

## Dependencies
The driver depends on I2C SMBus block access, platform data or OF parsing, interrupts, delayed work, mutexes, and the power-supply subsystem.

## Integration Points
OF compatible is `"ti,lp8727"`, I2C ID is `"lp8727"`, and source-local registration uses `module_i2c_driver(lp8727_driver)`. AC and USB supplies list `"main_batt"` as their supplicant.

## Risks
Several low-level read helpers ignore return values in status helpers, so stale stack data is possible if I2C errors occur in those paths. Battery optional properties return `0` even when platform callbacks are absent, which can leave values unset. IRQ setup is optional when no valid IRQ is provided, requiring polling. Device-tree child parsing assumes `charger-type` is readable before comparing strings.

## Test and Build Signals
Build signals visible in this source are `module_i2c_driver()`, I2C/OF device tables, and module metadata. Runtime signals include successful interrupt debounce handling, correct AC/USB online classification, battery status changing to full on EOC status, and charge parameter writes when external power changes. No local self-test is included.
