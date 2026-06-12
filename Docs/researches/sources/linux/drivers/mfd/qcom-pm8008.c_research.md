# Research: sources/linux/drivers/mfd/qcom-pm8008.c

## Purpose

This file is the Qualcomm PM8008 I2C PMIC MFD core. It claims the PMIC's second I2C address, creates primary and secondary regmaps, installs a custom regmap IRQ chip for PM8008 peripherals, and registers regulator, temperature alarm, and GPIO child devices.

## Important APIs/Data Structures

- `pm8008_irqs[]` describes eight IRQs across misc, temp alarm, and GPIO peripherals, including supported trigger types.
- `pm8008_get_irq_reg()` translates regmap-irq base/index pairs into PM8008's per-peripheral register layout.
- `pm8008_set_type_config()` programs edge/level and polarity configuration buffers for regmap-irq.
- `pm8008_irq_chip` uses main status, status, mask/unmask, ack, config bases, custom register mapping, and custom type configuration.
- `pm8008_cells[]` registers `pm8008-regulator`, `qpnp-temp-alarm`, and `pm8008-gpio`, with temp alarm memory and IRQ resources.

## Control Flow

- `pm8008_probe()` creates a devm dummy I2C client at `client->addr + 1` and attaches a secondary regmap named `secondary`.
- It initializes the default primary regmap last, obtains an optional active-low reset GPIO, and waits briefly after reset.
- Probe allocates a named IRQ-domain fwnode from the device node name and registers a cleanup action for it.
- It installs the PM8008 regmap IRQ chip with `devm_regmap_add_irq_chip_fwnode()` on the client IRQ.
- The regmap IRQ domain is stored in driver data for the GPIO child and passed to `devm_mfd_add_devices()` for child IRQ resource mapping.

## Dependencies

- Depends on I2C dummy devices, regmap, regmap-irq, IRQ domains/fwnodes, GPIO descriptors, MFD core, OF matching, and PM8008 child drivers.
- Matches DT compatible `qcom,pm8008`.
- Uses 16-bit register addresses and 8-bit values over both I2C addresses.

## Integration Points

- The GPIO child depends on `dev_get_drvdata()` returning the IRQ domain.
- Temperature alarm child receives a memory resource at `PM8008_TEMP_ALARM_ADDR` and the temp IRQ.
- The optional `reset` GPIO lets board DT control initial reset state.
- Regulator and other child drivers rely on the primary/secondary regmaps attached to the parent device.

## Risks

- Failure to claim the second I2C address prevents probe, so address conflicts are fatal.
- The default regmap must be attached after the secondary regmap; changing order can alter child lookup of the default map.
- IRQ register mapping is non-linear except for main status, so errors in `pm8008_get_irq_reg()` would misroute all child interrupts.
- Trigger type configuration manipulates multiple config buffers; unsupported types correctly return `-EINVAL` but board IRQ descriptions must be valid.

## Test/Build Signals

- Build signal: requires regmap-irq fwnode helpers and child MFD cell support.
- Probe signal: successful devices should create a named internal IRQ fwnode and add three child devices.
- IRQ signal: temp alarm and GPIO IRQs should support edge and level polarity changes through the regmap IRQ chip.
- Hardware signal: a reset GPIO, if present, should be driven low before the brief post-reset delay.
