# Research: sources/linux/drivers/gpio/gpio-i8255.c

## Purpose
This file provides a reusable GPIO/regmap library for Intel 8255 Programmable Peripheral Interface devices. It abstracts one or more 24-line PPIs into a gpiolib `gpio_regmap` controller and exports a managed registration helper to bus-specific drivers.

## Important APIs/Data Structures
The main exported API is `devm_i8255_regmap_register`. Internal constants define the 8255 port and control registers, 24 GPIOs per PPI, and direction control bits. `i8255_reg_mask_xlate` maps a logical GPIO offset to data or direction registers, while `i8255_ppi_init` initializes each PPI to MODE 0 output mode with output value zero.

## Control Flow
Registration validates `parent`, `map`, and `num_ppi`, initializes every PPI control/data register, fills `struct gpio_regmap_config`, and calls `devm_gpio_regmap_register`. Direction masks are derived by port: A, B, C upper nibble, or C lower nibble.

## Dependencies
It depends on regmap, gpio-regmap, module export infrastructure, and the local contract in `gpio-i8255.h`. The caller supplies the parent device, regmap, optional line names, and optional IRQ domain.

## Integration Points
The helper is exported in namespace `I8255`, so external drivers can wrap I/O, MMIO, or device-specific bus access with a regmap and reuse this implementation. Optional `irq_domain` support lets interrupt-capable wrappers attach IRQ mappings without changing this file.

## Risks
All PPIs are force-initialized to output mode and low value, which can be unsafe for boards expecting preserved power-on direction or level. The regmap is expected to have cache enabled and nonvolatile control registers; violating that header contract can break direction tracking.

## Test/Build Signals
Build signals include `EXPORT_SYMBOL_NS_GPL` and successful consumers importing the `I8255` namespace. Tests should validate multi-PPI offset translation, Port C nibble direction behavior, initialization register writes, and failure propagation from regmap writes or gpio-regmap registration.
