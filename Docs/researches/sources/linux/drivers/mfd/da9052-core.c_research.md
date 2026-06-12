# Research: sources/linux/drivers/mfd/da9052-core.c

## Purpose
This file is the shared MFD core for Dialog DA9052/DA9053 PMIC variants. It defines the register accessibility policy for regmap, exposes auxiliary ADC helpers, clears startup fault state, initializes the PMIC interrupt layer, and registers the DA9052 child devices used by regulator, RTC, GPIO, LED, battery, watchdog, hwmon, onkey, and touchscreen drivers.

## Important APIs/Data Structures
- `da9052_regmap_config` is exported for bus front ends and sets 8-bit registers/values, MAPLE cache, max register, and readable/writeable/volatile callbacks.
- `da9052_adc_manual_read()` starts a manual ADC conversion, waits on `da9052->done`, and returns the 10-bit result.
- `da9052_adc_read_temp()` converts the battery temperature result through `tbat_lookup`.
- `da9052_device_init()` and `da9052_device_exit()` are the core lifecycle entry points called by I2C/SPI transport drivers.
- `da9052_subdev_info` and `da9052_tsi_subdev_info` enumerate child MFD cells.

## Control Flow
Probe-time bus drivers allocate `struct da9052`, create the regmap, and call `da9052_device_init()`. The core initializes ADC locking/completion state, reads and clears `DA9052_FAULTLOG_REG`, runs optional platform init, stores the chip ID, initializes the IRQ chip, then registers common MFD children. The TSI child is added only when `dlg,tsi-as-adc` is absent. Cleanup removes MFD children and tears down IRQ support.

## Dependencies
- DA9052 headers for register definitions, platform data, and `struct da9052`.
- Kernel regmap, MFD core, interrupt, completion, mutex, and device property APIs.
- `da9052_irq_init()` and `da9052_irq_exit()` from the DA9052 IRQ companion file.

## Integration Points
- Transport drivers consume the exported regmap config and lifecycle functions.
- Child drivers use the MFD cells and exported ADC functions.
- The IRQ helper completes ADC conversions through the shared `done` completion.

## Risks
- The register allowlists are long and manual; missing or misclassifying a register can break regmap caching or block a child driver.
- ADC conversion depends on the IRQ path; missing `ADC_EOM` setup causes 500 ms timeouts.
- Fault log clearing writes hardware state during initialization, so diagnostics must be captured before the write if persistent history matters.

## Test/Build Signals
- Build requires the bus drivers to resolve `da9052_regmap_config` and `da9052_device_init()`.
- Runtime probe should show MFD child registration and no `da9052_irq_init failed` or ADC timeout messages.
- Hardware tests should exercise regulator registration, RTC/onkey interrupts, and manual ADC reads.
