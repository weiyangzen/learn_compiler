# Research: sources/linux/drivers/power/supply/bd71828-power.c

## Purpose

This file implements a ROHM PMIC power-supply driver for BD71815, BD71828, and BD72720-family charger/battery blocks. It registers two power supplies: an AC mains supply named `bd71828_ac` and a battery supply named `bd71828_bat`. The driver abstracts chip-specific register addresses through a register table while sharing property reads, charger control, current/voltage conversion, battery insertion handling, and IRQ notification logic.

## Important APIs and Data Structures

- `struct pwr_regs` maps logical charger, battery, ADC, DCIN, and configuration registers to chip-specific addresses and masks.
- `struct bd71828_power` stores regmap, chip type, device, registered supplies, register table, current conversion factor, sense resistor value, and function pointers for temperature and battery-inserted handling.
- `bd7182x_read16_himask()` and `bd7182x_write16()` provide big-endian 16-bit register helpers with high-byte masking.
- `bd71828_get_vbat()`, `bd71828_get_current_ds_adc()`, `bd71815_get_temp()`, and `bd71828_get_temp()` convert PMIC ADC readings to power-supply units.
- `bd71828_charger_get_property()` and `bd71828_battery_get_property()` expose AC and battery properties.
- `bd7182x_get_irqs()` registers chip-specific named IRQ handlers.

## Control Flow

Probe allocates state, selects the correct regmap from the parent MFD, chooses register maps and function pointers based on platform device id, reads the sense resistor property, initializes hardware, registers AC and battery power supplies, registers named IRQs, and enables wakeup. BD72720 uses the parent `wrap-map` regmap because it spans two I2C slave addresses; BD71815 and BD71828 use the default parent regmap.

Hardware initialization optionally writes a default DCIN collapse limit, checks battery insertion, enables fast watchdog auto behavior, writes a low-battery alarm threshold, and applies a BD71815-specific relaxation-detection mask. Battery insertion detection differs by chip: BD71828/BD72720 read and clear the PON bit, while BD71815 checks and sets XSTB.

AC properties read DCIN online state, DCIN voltage, and input current limit. The AC input-current limit is writable only for chips with a `dcin_set` register and is encoded in 50 mA steps up to 2 A. Battery properties read charge status and health from the charger state register, battery presence from temperature status, VBAT from ADC, signed current and average current from charge/discharge ADC direction bits, temperature, and charge behavior. Charge behavior toggles the charger-enable bit.

## Dependencies

The driver depends on ROHM MFD headers for register definitions and chip types, regmap, platform devices, firmware properties, power-supply core, and named IRQ resources from the parent MFD. It reads `rohm,charger-sense-resistor-micro-ohms` from the parent firmware node, defaulting to 30 milliohms when absent.

## Integration Points

Platform ids are `bd71815-power`, `bd71828-power`, and `bd72720-power`; the driver name is `bd718xx-power`. The AC supply declares `bd71828_bat` as a supplied device. IRQ integration is extensive and chip-specific: the file maps many named parent IRQ resources to handlers that call `power_supply_changed()` for AC, battery, or both. User space interacts with `POWER_SUPPLY_CHARGE_BEHAVIOUR_AUTO` and `POWER_SUPPLY_CHARGE_BEHAVIOUR_INHIBIT_CHARGE` through the battery supply.

## Risks

There are chip-specific TODOs and assumptions in IRQ handling and hardware initialization, especially for BD71815 and undocumented BD72720 states. `bd71815_get_temp()` calculates a temperature but does not assign it to `*temp`, which looks suspicious and should be tested before relying on BD71815 temperature reporting. Sense resistor configuration directly affects current scaling; a wrong firmware value will produce wrong current readings. Probe calls `bd71828_init_hardware(pwr)` without checking its return value, so initialization failures may not abort binding.

## Test and Build Signals

Build coverage should include all three platform ids, ROHM MFD headers, regmap, power-supply charge-behavior support, and firmware property APIs. Runtime tests should verify AC online/voltage/current-limit reads, writable AC current limit where supported, charger state to status/health mapping, signed current conversion for charge and discharge directions, temperature conversion per chip, charge-behavior toggling, sense-resistor scaling, chip-specific IRQ resource presence, and wakeup configuration.
