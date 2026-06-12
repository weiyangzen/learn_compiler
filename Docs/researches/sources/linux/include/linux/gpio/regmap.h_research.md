# Research: sources/linux/include/linux/gpio/regmap.h

## Purpose
This header defines a generic GPIO provider built on the kernel regmap API for register-oriented devices.

## Important APIs/Data Structures
`struct gpio_regmap_config` describes the parent device, regmap, optional fwnode/label/names, line count, register bases for data/set/clear/direction, stride, lines per register, optional IRQ domain or regmap IRQ chip, fixed-output bitmap, valid-mask callback, driver data, and custom `reg_mask_xlate()` translator. `GPIO_REGMAP_ADDR_ZERO` and `GPIO_REGMAP_ADDR()` allow address zero to be represented distinctly.

## Control Flow
A driver fills the config and calls `gpio_regmap_register()` or the device-managed variant. The implementation derives gpiolib callbacks from the configured register bases and translation callback. Unregister tears down the GPIO provider; `gpio_regmap_get_drvdata()` exposes driver-private data to callbacks.

## Dependencies
The header depends on regmap, optional regmap-irq support, gpiolib, IRQ domains, firmware nodes, and Linux device lifetime management.

## Integration Points
MFD, I2C, SPI, or MMIO drivers that already use regmap can expose GPIO bits with little custom code. Optional IRQ data connects regmap-irq domains to gpiolib IRQ support.

## Risks
Register-base combinations have strict rules: input-only, output-only, and direction-capable layouts require different fields. Direction-in and direction-out bases are mutually exclusive. Address zero requires the special macro to avoid being treated as absent.

## Test/Build Signals
Build signals include `CONFIG_GPIOLIB` and optionally `CONFIG_REGMAP_IRQ`. Runtime signals include correct register/mask translation, direction behavior for mixed fixed-output lines, valid-mask filtering, and IRQ-domain creation when requested.
