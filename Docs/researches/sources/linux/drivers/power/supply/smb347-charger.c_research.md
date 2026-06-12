# Research: sources/linux/drivers/power/supply/smb347-charger.c

## Purpose
`smb347-charger.c` is an I2C driver for Summit SMB345/SMB347/SMB358 battery chargers. It configures charger current/voltage/temperature limits, exposes mains and/or USB power supplies, handles charger interrupts, and optionally provides a USB VBUS regulator for OTG/host mode.

## Important APIs and Data Structures
- `struct smb347_charger` holds regmap, mains/USB supplies, VBUS regulator, chip ID, online flags, platform/battery configuration values, OTG state, and charge-control settings.
- Chip-specific lookup tables translate register selectors to current values for FCC, precharge, termination, input current, and compensation.
- Core helpers configure charge current, current limits, voltage limits, temperature limits, write-enable state, IRQ setup, power-source status, and start/stop charging.
- Power-supply descriptors `smb347_mains_desc` and `smb347_usb_desc` share `smb347_get_property()`.
- Regulator ops expose enable/disable and current limit for `smb347-usb-vbus`.

## Control Flow
- `smb347_probe()` parses device properties, requires at least mains or USB charging, initializes regmap, registers selected power supplies, imports battery info, initializes hardware, configures IRQs, and registers the VBUS regulator.
- `smb347_hw_init()` enables config writes, programs constraints, suspends USB if disabled, sets OTG behavior, configures charge-enable control, disables APSD IRQ, updates source status, and starts/stops charging.
- IRQ handling reads status/IRQ registers, reports charger errors, termination/taper, timeouts, and input undervoltage changes; source changes can start/stop charging and notify supplies.
- Property reads disable IRQs while reading live status when IRQ support is active.
- VBUS regulator enable disables charging, optionally toggles INOK polarity, presets/restores current limit, and sets OTG enable; disable clears OTG and restarts charger policy.

## Dependencies
- I2C, regmap with maple cache, power_supply, regulator framework, device properties/OF, threaded IRQs, and battery-info helpers.
- I2C IDs are `smb345`, `smb347`, and `smb358`; OF compatibles are `summit,smb345`, `summit,smb347`, and `summit,smb358`.
- Device properties under the `summit,*` namespace configure charging sources, limits, OTG, thermal compensation, charge control, and INOK polarity.

## Integration Points
- Registers `smb347-mains` and/or `smb347-usb` depending on firmware properties.
- Exposes `smb347-usb-vbus` regulator for USB host/OTG paths.
- Consumes battery info to override charge current, voltage, termination, and temperature limits.
- Notifies user space through `power_supply_changed()` on charger events and power-source changes.

## Risks
- IRQs are disabled around property reads; long regmap operations can delay event handling.
- VBUS regulator control deliberately disables charging and toggles INOK on some platforms, so board properties must be accurate.
- `current_to_hw()` floors to the nearest supported lower current, which may under-configure requested limits.
- The driver requires firmware to enable at least one of mains or USB charging; otherwise probe fails even if the chip is present.

## Test/Build Signals
- Build signal is `module_i2c_driver(smb347_driver)` plus regulator and power_supply framework linkage.
- Runtime validation should cover each chip ID table, mains-only/USB-only/both modes, IRQ and no-IRQ paths, battery-info import, VBUS enable/disable sequencing, current-limit rounding, and remove/shutdown cleanup.
