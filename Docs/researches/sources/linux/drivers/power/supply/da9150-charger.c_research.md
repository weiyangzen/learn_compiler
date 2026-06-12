# Research: sources/linux/drivers/power/supply/da9150-charger.c

## Purpose
Exposes DA9150 PMIC charger information as two power supplies: `da9150-usb` and `da9150-battery`. It reports USB input telemetry, battery charging state/health, charge limits, and switches OTG boost mode in response to USB PHY events.

## Important APIs/Data Structures
`struct da9150_charger` holds the DA9150 core pointer, USB and battery supplies, the currently online supply, USB PHY notifier/work, last USB event, and four IIO channels for IBUS, VBUS, junction temperature, and VBAT. The USB supply has online, voltage, current, and temp properties; the battery supply has status, online, health, present, charge type, voltage/current limits, and VBAT.

## Control Flow
Probe obtains IIO channels, registers both power supplies, reads initial VBUS status to choose the online source, optionally registers a USB PHY notifier, and requests four named charger IRQs. IRQ handlers notify affected supplies and update online source on VBUS changes. OTG notifier work writes DA9150 buck-control bits to enter OTG or charging mode.

## Dependencies
Uses DA9150 MFD register helpers, IIO channels, USB PHY notifier APIs, platform IRQ resources, threaded IRQs, and the power-supply core.

## Integration Points
Platform driver name is `"da9150-charger"`. It is intended as a child of a DA9150 MFD device and expects named IIO channels `CHAN_IBUS`, `CHAN_VBUS`, `CHAN_TJUNC`, and `CHAN_VBAT`, plus IRQ names `CHG_STATUS`, `CHG_TJUNC`, `CHG_VFAULT`, and `CHG_VBUS`.

## Risks
Manual `request_threaded_irq()` and `free_irq()` paths require exact cleanup sequencing before devm power supplies go away. `da9150_charger_remove()` frees IRQs without rechecking negative lookup results. OTG work is initialized only when a USB PHY is present, but removal always cancels it, relying on zeroed state being harmless.

## Test/Build Signals
Build uses `module_platform_driver()`. Runtime validation should check both supplies, IIO unit conversion, VBUS IRQ online-source changes, charger-status health mappings, OTG notifier register writes, and probe-failure cleanup for each IRQ stage.
