# Research: sources/linux/drivers/mfd/rk8xx-core.c

## Purpose

This file is the shared Rockchip RK8xx PMIC MFD core used by I2C and SPI frontends. It selects variant-specific child cells, pre-initialization register writes, regmap IRQ chips, power-off/restart behavior, and suspend/resume pin behavior for RK801/RK805/RK806/RK808/RK809/RK816/RK817/RK818 devices.

## Important APIs/Data Structures

- `struct rk808_reg_data` represents masked register writes used during variant pre-initialization.
- Variant MFD cell arrays such as `rk805s`, `rk806s`, `rk817s`, and `rk818s` define child functions and IRQ resources.
- Variant pre-init arrays configure regulator current limits, interrupt polarity, reset behavior, codec defaults, thermal thresholds, and voltage monitor behavior.
- Regmap IRQ arrays and chips define interrupt layouts for each PMIC variant.
- Exported APIs `rk8xx_probe()`, `rk8xx_shutdown()`, `rk8xx_suspend()`, and `rk8xx_resume()` are consumed by bus frontends.

## Control Flow

- `rk8xx_probe()` allocates `struct rk808`, stores variant and regmap, selects IRQ chip, pre-init array, and child cells by variant, and handles RK806 reset-mode configuration if present.
- Probe requires a core IRQ and installs the selected regmap IRQ chip, using `IRQF_SHARED` for RK806 dual-support.
- It applies all pre-init masked register writes, adds child MFD devices with the regmap IRQ domain, and optionally registers system power-off and restart handlers when power-controller properties are present.
- `rk808_power_off()` writes the variant-specific DEV_OFF bit; `rk808_restart()` supports restart for RK809/RK817.
- `rk8xx_shutdown()`, `rk8xx_suspend()`, and `rk8xx_resume()` adjust sleep/shutdown pin functions for variants that need explicit pin mode changes.

## Dependencies

- Depends on regmap, regmap-irq, MFD core, sys-off/reboot framework, device properties, IRQ core, and register definitions from `<linux/mfd/rk808.h>`.
- Bus-specific frontends must provide a ready regmap, variant ID, and IRQ.
- Child drivers include regulator, RTC, pwrkey, pinctrl, clkout, codec, and charger functions depending on variant.

## Integration Points

- `rk8xx-i2c.c` and `rk8xx-spi.c` call `rk8xx_probe()` after creating transport-specific regmaps.
- Child IRQ resources are resolved against the regmap IRQ domain returned by `devm_regmap_add_irq_chip()`.
- Board properties `system-power-controller`, `rockchip,system-power-controller`, and RK806 `rockchip,reset-mode` directly alter shutdown/restart behavior.
- PM operations from the I2C frontend delegate to `rk8xx_suspend()` and `rk8xx_resume()`.

## Risks

- Variant selection is a large switch; a wrong frontend variant ID installs the wrong IRQ map and child device set.
- The RK817 pre-init table contains many codec register writes, including vendor-defined registers, increasing regression risk for audio behavior.
- Probe refuses devices without a core IRQ, so platforms that do not wire the IRQ cannot use even non-interrupt children.
- System power-off/restart writes are one-way hardware actions; wrong register/bit selection would affect board power control.
- Pre-init writes run before child creation and any failure aborts the whole PMIC.

## Test/Build Signals

- Build signal: exported RK8xx core APIs must be available to I2C and SPI frontend modules.
- Probe signal: successful variant probe should add the expected child set and regmap IRQ domain.
- IRQ signal: pwrkey, RTC, charger, and other child IRQs should resolve according to the selected variant chip.
- Power signal: systems marked as power controllers should register high-priority sys-off handlers and perform variant-specific shutdown/restart writes.
