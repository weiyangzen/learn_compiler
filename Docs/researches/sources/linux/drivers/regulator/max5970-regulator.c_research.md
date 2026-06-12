# Research: sources/linux/drivers/regulator/max5970-regulator.c

## Purpose
This platform driver exposes MAX5970/MAX5978 hot-swap controller channels as regulator switches and also publishes voltage/current telemetry through hwmon. It supports protection limit programming and regulator fault notification from chip IRQs.

## Important APIs/data structures
`struct max5970_regulator` carries per-channel regmap, chip type, shunt resistor, channel index, and ADC scaling state. `regulators[]` describes the switch outputs. `max597x_switch_ops` combines enable/disable, status, over/under-voltage protection, over-current protection, and active discharge style regulator callbacks. Hwmon is implemented with `max5970_hwmon_ops` and `max5970_chip_info`.

## Control flow
`max597x_regulator_probe()` gets the parent I2C/regmap device, creates one data object per switch, parses `shunt-resistor-micro-ohms`, computes ADC range/scaling, registers each regulator, optionally registers hwmon, and sets up IRQ notification when `i2c->irq` is present. Fault handling reads and clears fault registers, maps status bits to regulator notification events, and uses `devm_regulator_irq_helper()`.

## Dependencies
The driver depends on the parent MFD/I2C device for regmap and IRQ, the regulator core, OF parsing, hwmon, and regulator IRQ helper APIs. Register constants come from MAX5970 headers included outside this file.

## Integration points
It is a platform child named by the parent hot-swap controller. Regulator consumers see switch-like rails, while system monitoring tools can read per-channel input voltage and current through hwmon.

## Risks
ADC and current values depend on correct shunt resistor DT data and range detection. IRQ setup degrades to a warning for non-deferred failures, so fault events may be absent while regulators still register. Protection thresholds are encoded into chip-specific registers and can silently fail if requested severities or ranges are unsupported.

## Test/build signals
Build with regulator, hwmon, regmap, and platform/MFD support. Runtime checks include registered regulator switches, hwmon attributes per active channel, correct current scaling with board shunt values, and regulator notifications on injected UV/OV/OC faults.
