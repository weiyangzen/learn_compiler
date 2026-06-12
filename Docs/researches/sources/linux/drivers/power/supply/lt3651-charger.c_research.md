# Research: sources/linux/drivers/power/supply/lt3651-charger.c

## Purpose
This file implements a GPIO-backed platform driver for the Analog Devices/Linear Technology LT3651 charger. It exposes the charger as a mains power supply and reports charger online state, charging status, and battery/charger health from GPIO pins.

## Important APIs and Data Structures
`struct lt3651_charger` stores the registered power supply, mutable descriptor, and GPIO descriptors for `acpr`, `fault`, and `chrg`.

`lt3651_charger_get_property()` maps `chrg_gpio` to charging/not charging status, `acpr_gpio` to online, and `fault_gpio` plus `chrg_gpio` to health. Missing optional GPIOs produce unknown status or health where appropriate.

## Control Flow
`lt3651_charger_probe()` allocates state, requires `"lltc,acpr"`, optionally gets `"lltc,fault"` and `"lltc,chrg"`, creates a descriptor named from the OF node, registers the power supply, then tries to request edge-triggered IRQs for each available GPIO. IRQ failures are warnings because polling still works.

Each GPIO IRQ calls `lt3651_charger_irq()`, which only emits `power_supply_changed()`.

## Dependencies
The driver depends on platform devices, GPIO descriptors, optional GPIO IRQ support, OF matching, and the power-supply subsystem.

## Integration Points
OF compatibles are `"lltc,ltc3651-charger"` for the deprecated spelling and `"lltc,lt3651-charger"`. Source-local registration uses `module_platform_driver(lt3651_charger_driver)`.

## Risks
GPIO polarity is delegated to firmware descriptors; wrong polarity reverses status/health. If GPIO IRQs are unavailable, userspace must poll properties. The descriptor name dereferences `pdev->dev.of_node->name`, so non-OF instantiation would need care despite the platform alias.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, `MODULE_DEVICE_TABLE(of, ...)`, the platform alias, and module metadata. Runtime signals include readable `ONLINE`, `STATUS`, and `HEALTH`, plus `power_supply_changed()` events on GPIO edges when IRQs are available. No local automated tests are present.
