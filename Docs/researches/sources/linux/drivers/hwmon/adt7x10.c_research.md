# Research: sources/linux/drivers/hwmon/adt7x10.c

## Purpose
Contains shared hwmon logic for ADT7410/ADT7420 I2C sensors and ADT7310/ADT7320 SPI sensors. It handles temperature conversion, limit and hysteresis sysfs operations, alarm reporting, IRQ notifications, configuration setup, and suspend/resume for the transport-specific wrappers.

## Important APIs/data structures
- `struct adt7x10_data`: stores the regmap, active and original configuration bytes, and whether the first temperature conversion is valid.
- `ADT7X10_REG_TEMP[]`: maps common temperature roles to logical registers.
- `adt7x10_temp_ready()`: polls status until the not-ready bit clears.
- `ADT7X10_TEMP_TO_REG()` and `ADT7X10_REG_TO_TEMP()`: convert millidegrees C to/from the device 1/128 C register format, with 13-bit masking when needed.
- `adt7x10_temp_read/write()`, `adt7x10_hyst_read/write()`, and `adt7x10_alarm_read()`: implement standard hwmon temp attributes.
- `adt7x10_irq_handler()`: reads status and sends hwmon notifications for low/high/critical alarms.
- `adt7x10_probe()`: exported common probe used by `adt7410.c` and `adt7310.c`.
- `adt7x10_dev_pm_ops`: exported suspend/resume operations.

## Control flow
- Transport drivers create a regmap and call `adt7x10_probe()` with device, chip name, IRQ, and regmap.
- Common probe allocates state, reads and saves the old config, sets continuous conversion, 16-bit resolution, comparator/event behavior and normal polarity, writes the new config if needed, registers a devm action to restore the old config, registers the hwmon device, and optionally requests a threaded IRQ.
- The first temperature input read waits for a valid conversion by polling status, then subsequent reads use regmap directly.
- Hysteresis reads combine the 4-bit hysteresis register with the selected limit register and expose absolute millidegree values. Hysteresis writes calculate a delta from the high alarm limit.
- Suspend writes power-down mode into the config register; resume restores the active config.

## Dependencies
- Regmap supplied by the transport wrapper.
- hwmon modern info API and hwmon event notification.
- IRQ framework for optional alarm interrupt handling.
- Jiffies/delay helpers and managed device actions.

## Integration points
- Exports `adt7x10_probe()` and `adt7x10_dev_pm_ops` for the SPI and I2C frontend files.
- Depends on `adt7x10.h` for shared logical register numbers and prototypes.
- User-visible hwmon channels are identical across supported I2C and SPI devices because transport differences are hidden behind regmap.

## Risks
- Configuration is intentionally changed at probe and restored only through devm cleanup; unexpected reset or resume behavior can affect conversion mode.
- Hysteresis write uses the high alarm register as the reference limit, so one hysteresis value backs multiple exposed hysteresis attributes.
- IRQ notifications depend on status bits being readable and meaningful after the interrupt; the handler treats read errors as handled.
- 13-bit versus 16-bit temperature conversion depends on the current resolution bit cached in `data->config`.

## Test/build signals
- Build signal is successful compilation as shared code linked with at least one transport wrapper and successful `EXPORT_SYMBOL_GPL(adt7x10_probe)`.
- Runtime signals include registered temp hwmon attributes, working limit writes, correct alarm bits, optional hwmon events on IRQ, and suspend/resume register writes.
- No selftests are present; validation should exercise both `adt7410.c` and `adt7310.c` transports.
