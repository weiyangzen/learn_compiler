# Research: sources/linux/drivers/power/supply/max77759_charger.c

## Purpose

This platform driver exposes the MAX77759 charger as a USB power_supply and registers a fixed 5 V `chgin-otg` regulator for OTG boost mode. It initializes fast-charge and float-voltage limits, reacts to charger IRQs, and follows a TCPM source power_supply notifier to set input current and charger mode.

## Important APIs and Data Structures

`struct max77759_charger` stores the child device, parent charger regmap, power_supply, OTG regulator, power_supply notifier, TCPM source pointer, retry work, IRQ numbers, and protected mode state. Linear ranges encode fast charge current, float voltage, and CHGIN input current limits. `charger_set_mode()` is the central mode transition function and guards transitions with a mutex.

Power-supply helpers decode online, present, status, charge type, health, fast charge current, float voltage, and input current. Regulator callbacks `enable_chgin_otg()`, `disable_chgin_otg()`, and `chgin_otg_status()` switch between OFF and OTG boost mode.

## Control Flow

Probe inherits the parent OF node, obtains the parent `"charger"` regmap, initializes locks, registers the power_supply, initializes charger mode and limits, registers the OTG regulator, sets up delayed work, registers a power_supply notifier, registers cleanup for the notifier, and requests all named charger IRQs.

`max77759_charger_init()` reads the current hardware mode, turns the charger off, derives charge current and float voltage from battery info or defaults, programs limits, unlocks protected registers, disables wireless charging input and watchdog, and relocks protected registers. TCPM notifier events for power supplies whose names contain `tcpm-source` schedule work that reads `CURRENT_MAX` and `ONLINE`; online sources program input current and enable charger buck mode, while offline/zero-current sources turn the charger off. Failures retry a bounded number of times.

## Dependencies

The driver depends on the MAX77759 MFD parent and charger regmap, platform IRQ resources named after the `FOREACH_IRQ` list, regmap, linear-range helpers, regulator framework, power_supply notifier infrastructure, delayed work helpers, and mutex cleanup macros.

## Integration Points

It binds to platform ID `max77759-charger` and uses `dev_get_regmap(dev->parent, "charger")`. It reports charger state to power_supply consumers, receives Type-C/TCPM source updates through the global power_supply notifier, and exposes OTG boost control through the regulator framework.

## Risks

The TCPM matching uses a substring check against `tcpm-source`, so naming conventions are part of behavior. Charger mode transitions reject direct switching between charging and OTG without going through OFF, which is correct for safety but can surprise regulator/power-supply clients if they race. `set_fast_charge_current_limit()` and `set_float_voltage_limit()` reject values outside linear ranges; malformed battery-info can fail initialization. Interrupt setup is all-or-nothing across many named IRQ resources.

## Test and Build Signals

Build requires the MAX77759 MFD header, regulator, power_supply, linear ranges, and platform IRQ support. Runtime tests should verify default and battery-info-derived limits, protected-register relock on failure, all named IRQ registration, `power_supply_changed()` on IRQs, TCPM notifier retry behavior, and legal/illegal mode transitions for charger and OTG regulator users.
