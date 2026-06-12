# Research: sources/linux/drivers/power/supply/rt9467-charger.c

## Purpose

This file implements the Richtek RT9467/RT9466 charger driver. It exposes a USB charger power supply with writable charge/input settings, registers an OTG VBUS regulator, performs ADC measurements, runs optional AICL, handles BC1.2 attach/detach state through regmap IRQs, supports ship-mode sysfs control, and applies charger initialization after chip reset and vendor-ID validation.

## Important APIs/Data Structures

- `struct rt9467_chg_data` stores device/regmap data, regmap fields, regmap IRQ data, power supply, ADC/attach/current locks, OTG regulator, AICL completion, cached USB type, old status bits, vendor ID, and cached ICHG/IEOC values.
- `enum rt9467_fields`, `rt9467_chg_fields[]`, and `rt9467_ranges[]` define register fields and linear conversions for AICR, VOREG, VMIVR, ICHG, IPREC, IEOC, and AICL threshold.
- `rt9467_irq_chip` maps charger IRQ registers into Linux virtual IRQs.
- `rt9467_otg_desc` describes the OTG regulator with voltage/current selectors and optional enable GPIO parsing.
- `rt9467_chg_psy_desc` exposes the charger power-supply properties.
- `sysoff_enable` sysfs attribute maps to ship mode.

## Control Flow

`rt9467_charger_probe()` allocates state, optionally asserts the charge-enable GPIO, initializes regmap and bulk regmap fields, validates vendor ID, resets the chip, adds the regmap IRQ chip, initializes mutexes and AICL completion, runs charger initialization, registers the OTG regulator, registers the power supply, and requests selected IRQ handlers.

`rt9467_do_charger_init()` clears ADC state, caches ICHG/IEOC, unmasks PWR_RDY and MIVR status change bits, selects AICR as input-current-limit source, waits for AICR ramping, disables hardware ILIM, raises inductor OCP level, enables charge termination, configures a 12-hour fast-charge timer, and toggles BC1.2 detection.

Power-supply getters read status, online, ADC voltage/current, current max based on cached USB type, charge current/voltage, input current/voltage limit, USB type, precharge current, and termination current. Setters write charger enable, high-impedance mode, charge current, charge voltage, input current, input voltage, precharge current, and termination current. Writing `INPUT_CURRENT_LIMIT` with `-1` triggers AICL and waits for the AICL completion IRQ.

IRQ handling includes status-change MIVR back-boost workaround, watchdog kick by reading device ID, attach/detach USB type reporting, and AICL measurement completion.

## Dependencies

- I2C regmap and a valid client IRQ.
- Optional `charge-enable` GPIO.
- Regmap IRQ framework.
- Regulator framework for OTG VBUS.
- Power-supply framework with sysfs attribute group support.
- OF compatible `richtek,rt9467`.

## Integration Points

- Registers `rt9467-charger` as a USB supply with SDP/CDP/DCP/UNKNOWN USB types.
- Registers OTG regulator `rt9476-usb-otg-vbus` using regmap-backed enable, voltage, and current selectors.
- Exposes `sysoff_enable` under the power-supply device for ship-mode control.
- Uses regmap IRQ virtual IRQs rather than a monolithic threaded IRQ.
- Distinguishes RT9466 and RT9467 by vendor ID; RT9466 requests fewer USB attach/detach handlers.

## Risks

- `RT9467_NUM_VOTG` is computed as a raw voltage span plus one, not divided by step size; this may overstate regulator voltage selector count.
- The ADC path serializes access but waits synchronously; property reads can block for conversion time or timeout.
- AICL uses a completion that is also completed on device cleanup to unblock waiters; races around removal must preserve this behavior.
- `POWER_SUPPLY_PROP_ONLINE` setter writes high-impedance mode directly from `val->intval`, which may be semantically inverted relative to callers expecting online true.
- The driver resets the chip during probe, so board defaults are replaced by driver initialization.

## Test/Build Signals

- Build should cover regmap IRQ, regmap-field bulk allocation, linear ranges, completions, GPIO consumer, regulator, sysfs, and power-supply APIs.
- Probe tests should cover bad vendor ID, reset failure, missing IRQ, regmap IRQ add failure, OTG regulator registration, and power-supply registration.
- Runtime tests should read/write all writable properties, verify ADC scaling, trigger AICL via input current `-1`, test attach/detach USB type updates, watchdog IRQ handling, MIVR workaround, OTG regulator controls, and `sysoff_enable`.
