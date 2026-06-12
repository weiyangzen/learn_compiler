# Research: sources/linux/drivers/mfd/da9055-core.c

## Purpose
This file is the core MFD support for the Dialog DA9055 PMIC. It defines register accessibility for regmap, models the PMIC interrupt map, declares child MFD cells, initializes event clearing and IRQ handling, and tears down the device on removal.

## Important APIs/Data Structures
- `da9055_regmap_config` is exported for the I2C transport and defines 8-bit register/value access with MAPLE caching.
- `da9055_irqs` and `da9055_regmap_irq_chip` map event registers A-C to logical IRQs such as onkey, alarm, tick, hwmon, and regulator limit.
- `da9055_devs` registers child devices including regulators, onkey, RTC, hwmon, and watchdog with OF-compatible names where relevant.
- `da9055_device_init()` and `da9055_device_exit()` are the core lifecycle functions.

## Control Flow
The bus driver creates `struct da9055` and calls `da9055_device_init()`. The core optionally runs platform init, selects an IRQ base, clears three event registers by group write, adds the regmap IRQ chip, records the allocated IRQ base, and registers MFD cells. Exit removes the regmap IRQ chip and child devices.

## Dependencies
- DA9055 core, pdata, and register headers.
- Regmap, MFD core, IRQ, and mutex/kernel module APIs.
- DA9055 helper functions such as `da9055_group_write()` provided by the shared DA9055 interface.

## Integration Points
- The I2C driver consumes the exported regmap config and lifecycle functions.
- Child drivers receive named IRQ resources from the regmap IRQ domain.
- Platform data can provide pre-initialization and a fixed IRQ base for legacy board files.

## Risks
- Event clearing writes `0xff` to all three event registers before IRQ registration; pending events may be lost during probe.
- `DA9055_IRQ_ADC_MASK` and `DA9055_IRQ_BUCK_ILIM_MASK` share the same bit value but different register offsets; mapping mistakes would route the wrong child IRQ.
- Register access lists are manual and must match silicon capabilities.

## Test/Build Signals
- Build signal is successful export/use of `da9055_regmap_config`.
- Runtime probe should show child devices under the DA9055 parent and no regmap IRQ setup failures.
- RTC alarm, onkey, hwmon ADC, and regulator limit IRQs are useful integration tests.
