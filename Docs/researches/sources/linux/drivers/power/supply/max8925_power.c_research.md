# Research: sources/linux/drivers/power/supply/max8925_power.c

## Purpose

This platform driver exposes MAX8925 MFD power functions as three power supplies: AC, USB, and battery. It handles charger IRQs, enables/disables charging through parent registers and optional platform callbacks, and reads charger/battery voltage/current through the MAX8925 ADC block.

## Important APIs and Data Structures

`struct max8925_power_info` stores the parent chip, GPM and ADC I2C clients, three power_supply handles, online flags, configuration bits from platform data/DT, and an optional platform `set_charger()` callback. `start_measure()` triggers ADC measurements and reads two-byte ADC result registers.

`max8925_ac_get_prop()`, `max8925_usb_get_prop()`, and `max8925_bat_get_prop()` implement properties for the three descriptors. `max8925_charger_handler()` maps parent charger IRQs to online state changes, charger enable/disable, and debug logging.

## Control Flow

Probe obtains platform data from a `charger` child DT node or legacy platform data, allocates state, registers AC and USB supplies with `supplied_to` information, registers the battery supply, copies configuration, and calls `max8925_init_charger()`.

Initialization requests a range of parent IRQs, initializes online flags by measuring charger voltage and reading charger status, disables charging, and programs top-off and fast-charge settings. Remove calls `max8925_deinit_charger()` to free the IRQ range.

## Dependencies

The driver depends on the MAX8925 MFD core and helper APIs (`max8925_reg_read`, `max8925_set_bits`, bulk ADC reads), platform IRQ base numbering, DT/platform data, I2C child clients for GPM/ADC, and the power_supply class.

## Integration Points

It binds as platform driver `max8925-power` below the MFD parent. The AC and USB supplies can declare downstream supplicants through platform data. Optional board code can be notified through `set_charger()` when the driver toggles charging.

## Risks

The IRQ request macro logs failures but does not fail initialization, so the driver can run with missing event handling. ADC helper calls do not check write/read errors before using the result. USB online is initialized to zero and there is no USB insertion IRQ handling in this file. Battery current conversion assumes a 0.02 ohm sense resistor and sets negative/zero currents to zero.

## Test and Build Signals

Build requires the MAX8925 MFD header and power_supply support. Runtime checks should verify all three supplies register, IRQs are requested/freed, charger status bits correctly set battery presence and AC online, ADC readings scale to expected microvolts/current, and top-off/fast-charge platform data maps to `CHG_CNTL1` fields.
