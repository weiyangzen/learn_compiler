# Research: sources/linux/drivers/mfd/da9063-core.c

## Purpose
This file is the shared core for Dialog DA9063 and DA9063L PMIC modules. It defines common and DA9063-only MFD cells, clears the PMIC fault log, initializes PMIC interrupts, and registers child devices under the parent MFD.

## Important APIs/Data Structures
- `da9063_common_devs` registers regulators, LEDs, watchdog, hwmon, onkey, and vibration cells.
- `da9063_devs` registers the RTC cell present only on full DA9063, not DA9063L.
- `da9063_clear_fault_log()` reads `DA9063_REG_FAULT_LOG`, logs recognized fault bits, and writes them back to clear.
- `da9063_device_init()` is the lifecycle entry called by the I2C driver.

## Control Flow
The I2C transport detects chip type/variant and creates the regmap before calling `da9063_device_init()`. The core clears fault logs, initializes bookkeeping fields, stores the parent IRQ, calls `da9063_irq_init()`, fetches the IRQ base from regmap-irq, and registers common MFD children. If `da9063->type` is `PMIC_TYPE_DA9063`, it also registers the RTC child.

## Dependencies
- DA9063 core and register headers.
- Regmap, MFD core, IRQ, mutex/delay/module APIs.
- `da9063_irq_init()` from the DA9063 IRQ companion file.

## Integration Points
- `da9063-i2c.c` supplies `struct da9063`, regmap, type, variant code, and parent IRQ.
- Child drivers consume MFD names and IRQ resources for regulators, hwmon ADC-ready, onkey, watchdog, RTC, LEDs, and vibration.
- Device tree child matching is provided for watchdog, hwmon/onkey, and RTC through cell `of_compatible` fields.

## Risks
- The core requires IRQ initialization; a missing or invalid parent IRQ prevents child registration.
- DA9063L intentionally lacks the RTC cell, so child expectations must match the chip type.
- Fault log clearing can erase useful boot diagnostics after probe.

## Test/Build Signals
- Build should resolve `da9063_irq_init()` and the DA9063 MFD child driver names.
- Runtime probe should not log `Cannot initialize interrupts` or `Failed to add child devices`.
- DA9063 and DA9063L should be tested separately because their child sets differ.
