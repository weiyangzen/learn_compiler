# Research: sources/linux/drivers/mfd/sec-i2c.c

## Purpose
This file is the I2C frontend for Samsung S5M/S2M/S2MP PMIC MFD devices. It selects the correct register map for each compatible and delegates common child and IRQ setup to `sec_pmic_probe()`.

## Important APIs/Data Structures
`struct sec_pmic_i2c_platform_data` maps OF compatibles to a `regmap_config` and `device_type`. `sec_pmic_i2c_probe()` initializes the regmap and calls the common core. Volatile-register callbacks such as `s2mpa01_volatile()`, `s2mps11_volatile()`, and `s2mpu02_volatile()` keep interrupt mask registers cacheable while treating most other registers as volatile.

## Control Flow
Probe fetches match data, initializes an I2C regmap with the selected config, and calls `sec_pmic_probe(&client->dev, device_type, client->irq, regmap_pmic, client)`. Shutdown delegates to `sec_pmic_shutdown()`.

## Dependencies
The driver depends on I2C, regmap, PM sleep ops from `sec_pmic_pm_ops`, OF matching, Samsung PMIC register headers, and `sec-core.h`. It does not register MFD children directly.

## Integration Points
OF compatibles include `samsung,s2dos05`, `samsung,s2mpa01-pmic`, `samsung,s2mps11-pmic`, `samsung,s2mps13-pmic`, `samsung,s2mps14-pmic`, `samsung,s2mps15-pmic`, `samsung,s2mpu02-pmic`, `samsung,s2mpu05-pmic`, and `samsung,s5m8767-pmic`. The common core owns child-device selection after this frontend supplies the regmap and type.

## Risks
The volatile callbacks are reused across several related chips; register layout divergence could make caching wrong. Some configs omit `max_register` and cache type, so they rely on regmap defaults. Missing IRQs are passed through to common IRQ setup, where behavior varies by device type.

## Test/Build Signals
Build with Samsung I2C MFD support and child drivers. Runtime signals include regmap initialization for each compatible, common probe success, interrupt behavior through `sec-irq.c`, PM suspend/resume callbacks, and shutdown behavior for manual-poweroff boards.
