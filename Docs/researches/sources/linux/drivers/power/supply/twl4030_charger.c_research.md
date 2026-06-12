# Research: sources/linux/drivers/power/supply/twl4030_charger.c

## Purpose
This TWL4030/TPS65950 BCI driver controls AC, USB, and backup-battery charging and exposes AC and USB charging paths through power-supply devices.

## Important APIs and Data Structures
- `struct twl4030_bci` contains AC/USB `power_supply` handles, USB PHY notifier state, IRQ numbers, IIO VAC channel, charging modes, current limits, delayed current ramp work, and charger event state.
- `twl4030_bci_ac_desc` and `twl4030_bci_usb_desc` expose `STATUS`, `ONLINE`, `VOLTAGE_NOW`, `CURRENT_NOW`, and writable `INPUT_CURRENT_LIMIT`.
- Sysfs `mode` accepts `off`, `auto`, and `continuous` for USB, and `off` or `auto` for AC.
- Register conversion helpers `regval2ua()` and `ua2regval()` translate BCI current register values and CGAIN state.

## Control Flow
Probe initializes default current thresholds and modes, requests VAC IIO and optional USB PHY notifier, registers AC and USB power supplies, requests charger and BCI IRQs, unmasks monitoring interrupts, creates mode sysfs files, enables AC charging, processes the current USB PHY event if available, and configures backup charging from platform data or DT. USB notifier events schedule work that enables/disables USB charging. Current updates select AC current when VAC is available, otherwise ramp USB current toward a target while monitoring VBUS voltage. IRQ handlers report plug events, BCI state changes, and fault conditions, then notify affected supplies. Remove disables AC/USB/backup charging, removes sysfs files, and masks BCI interrupts.

## Dependencies
The driver depends on TWL MFD I2C helpers, TWL interrupt registers, power-supply core, optional IIO `vac` channel, optional USB PHY notifier/runtime PM support, platform data or DT backup-battery properties, and delayed work.

## Integration Points
The platform driver binds as `twl4030_bci` and OF compatible `ti,twl4030-bci`. The module parameter `allow_usb` influences the default USB current target. Userspace can read standard power-supply properties and write `input_current_limit` or the custom `mode` sysfs attribute under the supply devices.

## Risks
Several register writes in mode transitions overwrite `ret` without checking each intermediate result, so partial configuration failures can be hidden. USB current ramping depends on VBUS ADC readings and may schedule repeated delayed work. The custom sysfs file is not managed by devm and must stay paired with remove. Optional USB PHY and VAC channel absence changes behavior significantly.

## Test and Build Signals
Build requires TWL MFD, USB PHY, IIO, and power-supply APIs. Runtime validation should cover AC and USB online/status/current reporting, mode sysfs writes, input-current-limit writes, USB notifier behavior, current ramp under VBUS droop, IRQ fault logging, and remove-time interrupt masking and sysfs cleanup.
