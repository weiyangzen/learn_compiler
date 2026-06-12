# Research: sources/linux/drivers/power/supply/axp20x_ac_power.c

## Purpose

This file implements the AC input power-supply driver for X-Powers AXP20X, AXP22X, and AXP813 PMIC variants. It registers a `POWER_SUPPLY_TYPE_MAINS` device that exposes ACIN presence, ACIN availability, and, where hardware supports it, AC input voltage/current readings or ACIN path configuration. The driver is a child platform driver of the AXP20x MFD and relies on the parent regmap and regmap IRQ controller for PMIC register access and AC plug/remove events.

## Important APIs and Data Structures

- `struct axp20x_ac_power` is the runtime state. It stores the parent `regmap`, registered `power_supply`, optional IIO channels `acin_v` and `acin_i`, an AXP813-specific `has_acin_path_sel` flag, and a counted flexible IRQ array.
- `struct axp_data` is the per-compatible variant table. It selects the `power_supply_desc`, IRQ names, whether ACIN ADC channels are required, and whether the ACIN path select bit exists.
- `axp20x_ac_power_get_property()` implements the power-supply read API for health, present, online, voltage, current, minimum voltage, and input current limit depending on descriptor property lists.
- `axp813_ac_power_set_property()` and `axp813_ac_power_prop_writeable()` expose write support for AXP813 ACIN online/path selection, voltage hold threshold, and input current limit.
- `axp20x_ac_power_irq()` is the event hook; it only calls `power_supply_changed()`.

## Control Flow

Probe first rejects unavailable device-tree nodes and missing parent AXP20x MFD drvdata. It selects variant data with `of_device_get_match_data()`, allocates state sized for the variant IRQ count, and optionally obtains `acin_v` and `acin_i` IIO channels for AXP20X variants with ACIN ADC support. It then stores the parent regmap, registers the power-supply device with variant-specific descriptors, and finally requests named ACIN IRQs through the parent regmap IRQ controller. IRQs are requested after `devm_power_supply_register()` because they may fire immediately.

Property reads are direct register or IIO operations. Health and presence check `AXP20X_PWR_INPUT_STATUS` ACIN present bit. Online checks the ACIN available bit and, on AXP813, additionally reads `AXP813_ACIN_PATH_CTRL` because the ACIN path select bit can disable ACIN even when the availability bit is set. Voltage/current readings use IIO processed values and scale mV to uV or mA to uA. AXP813 voltage-min and current-limit values are decoded from `AXP813_ACIN_PATH_CTRL` bitfields.

Suspend/resume allows only the first IRQ, `ACIN_PLUGIN`, as a wake source when the supply device may wake the system; remaining nested threaded IRQs are disabled during suspend and restored on resume.

## Dependencies

The driver depends on Linux power-supply core, platform driver infrastructure, regmap, regmap IRQs from the parent AXP20x MFD, device tree matching, and IIO consumers for variants that expose ACIN ADC channels. Register constants come from `<linux/mfd/axp20x.h>`. PM behavior uses `CONFIG_PM_SLEEP` through `SIMPLE_DEV_PM_OPS`.

## Integration Points

The MFD parent must provide `struct axp20x_dev`, a regmap, and a regmap IRQ chip. Device tree compatible strings map to `x-powers,axp202-ac-power-supply`, `x-powers,axp221-ac-power-supply`, and `x-powers,axp813-ac-power-supply`. For AXP20X ACIN ADC operation, firmware must also expose IIO channel names `acin_v` and `acin_i`. User space sees power-supply names `axp20x-ac`, `axp22x-ac`, or `axp813-ac`.

## Risks

The online calculation for AXP813 is easy to misread because the code says ACIN path select disables ACIN, but the final value is assigned from the path select bit itself. Any change needs to verify actual hardware polarity. AXP813 setters accept only specific ranges but do not round or validate step alignment beyond integer conversion macros. Missing IIO channels return probe errors or deferral, so board descriptions must be complete for ADC-enabled variants. IRQ order matters for wake behavior because suspend assumes the first IRQ is the plug event.

## Test and Build Signals

Build coverage should include OF, power-supply, regmap, IIO consumer, and PM sleep combinations. Runtime signals include successful power-supply registration, successful acquisition of ACIN IIO channels on AXP20X, and successful named IRQ requests for `ACIN_PLUGIN` and `ACIN_REMOVAL`. Useful functional tests are AC plug/remove notifications, sysfs reads for `present` and `online`, AXP20X voltage/current unit scaling, AXP813 writes to `online`, `voltage_min`, and `input_current_limit`, and suspend wake from AC insertion.
