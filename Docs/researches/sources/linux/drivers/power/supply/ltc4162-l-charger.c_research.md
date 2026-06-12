# Research: sources/linux/drivers/power/supply/ltc4162-l-charger.c

## Purpose
This file implements an I2C charger driver for LTC4162-L, LTC4162-F, LTC4162-S, and LTC4015 charger/controllers. It exposes charger status, input telemetry, programmable charge settings, die temperature, termination current, custom sysfs telemetry, and SMBus alert handling.

## Important APIs and Data Structures
`struct ltc4162l_info` stores the I2C client, regmap, charger supply, chip-info table, charge/input sense resistor values, and cached cell count. `struct ltc4162l_chip_info` holds per-chip conversion functions and scaling constants.

Status enums model datasheet charger states and charge-status bits. Per-chemistry conversion functions translate raw VBAT/VCHARGE registers for Li-ion, LiFePO4, and lead-acid configurations. Writable power-supply properties include constant charge current max, constant charge voltage max, input current limit, and charge termination current.

Custom sysfs attributes include `charge_status`, `vbat`, `vbat_avg`, `ibat`, `force_telemetry`, and `arm_ship_mode`.

## Control Flow
`ltc4162l_probe()` checks SMBus word support, allocates state, gets chip match data, initializes a little-endian 16-bit cached regmap, reads required `lltc,rsnsb-micro-ohms` and `lltc,rsnsi-micro-ohms`, optionally accepts `lltc,cell-count`, duplicates the descriptor to set the chip-specific name, registers the mains power supply with custom attribute groups, disables unused threshold alerts, enables charger-state and charge-status alerts, and clears pending interrupts.

Property reads dispatch to status, health, online, input voltage/current, charge-current, charge-voltage, input-limit, temperature, and termination-current helpers. Property writes compute register DAC values from user-supplied micro-units and sense resistors.

SMBus alerts call `ltc4162l_alert()`, which clears alert registers and emits `power_supply_changed()`.

## Dependencies
The driver depends on I2C SMBus word-data support, regmap with cache metadata, OF/I2C match data, firmware properties for sense resistors, sysfs attribute groups through the power-supply config, and the power-supply subsystem.

## Integration Points
OF compatibles and I2C IDs include `"lltc,ltc4015"`, `"lltc,ltc4162-f"`, `"lltc,ltc4162-l"`, and `"lltc,ltc4162-s"`. Source-local registration uses `module_i2c_driver(ltc4162l_driver)`.

## Risks
Accurate telemetry depends on correct sense resistor properties; zero is rejected. Cell count may initially be unknown, causing some voltage setters to return `-EBUSY`. Per-chemistry lead-acid ranges differ between LTC4162 and LTC4015, so incorrect match data produces wrong scaling. Ship-mode and force-telemetry sysfs writes directly program hardware behavior.

## Test and Build Signals
Build signals visible in this source are `module_i2c_driver()`, I2C/OF device tables, SMBus alert callback wiring, and module metadata. Runtime signals include successful power-supply registration under the chip name, readable custom sysfs attributes, valid SMBus alert handling, and correct range rejection for programmable charge settings. No local self-test exists.
