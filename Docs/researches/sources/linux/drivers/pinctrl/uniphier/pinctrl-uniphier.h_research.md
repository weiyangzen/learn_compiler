# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier.h

## Purpose
This header defines the shared contract between UniPhier SoC-specific pinctrl data files and the common UniPhier pinctrl implementation. It standardizes how pins encode electrical attributes, how groups/functions are described, and how SoC data is passed into the common probe path.

## Important APIs/Data Structures
The header defines bit packing for pin metadata in `pinctrl_pin_desc.drv_data`: input-enable control, drive-control index, drive type, pull-up/down control index, and pull direction. Helper accessors such as `uniphier_pin_get_iectrl()`, `uniphier_pin_get_drvctrl()`, `uniphier_pin_get_drv_type()`, `uniphier_pin_get_pupdctrl()`, and `uniphier_pin_get_pull_dir()` decode that packed value.

Key structures are `struct uniphier_pinctrl_group`, `struct uniphier_pinmux_function`, and `struct uniphier_pinctrl_socdata`. The SoC data includes pins, groups, functions, an optional `get_gpio_muxval` callback, and capability flags `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL` and `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`.

## Control Flow
This file has no runtime control flow by itself. Its macros shape compile-time data declarations. `UNIPHIER_PINCTRL_GROUP` adds a `BUILD_BUG_ON_ZERO` check so pin and mux-value arrays must have the same length. Runtime starts when a SoC driver calls `uniphier_pinctrl_probe()`.

## Dependencies
It depends on Linux `bits.h`, `bug.h`, `kernel.h`, and `pinctrl/pinctrl.h`. It forward-declares `struct platform_device` and exposes the common probe and PM symbols implemented outside this header.

## Integration Points
All UniPhier SoC pinctrl files include this header. The macros create consistent table layouts for the common driver, while the capability flags let specific SoCs opt into hardware-specific handling without changing the table format.

## Risks
Packed bitfield widths are a hard ABI inside this driver family. Adding larger control indexes or new drive/pull types without updating masks and shifts would truncate values. Casting packed integer attributes through `void *` also requires consistent decoding assumptions in the common implementation.

## Test/Build Signals
Build failures from macro checks are the main immediate signal. Broader validation comes from compiling all UniPhier SoC files that use the header and probing at least one board per capability combination.
