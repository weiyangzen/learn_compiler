# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm281xx.c

## Purpose

This file implements the Broadcom BCM281xx-family pinctrl driver, with data and behavior for both BCM281xx and BCM21664 variants. It exposes one-pin groups, alternate pinmux functions, and generic pin configuration writes backed by MMIO regmap registers.

## Important APIs/data structures

- Register bit macros define the common function select field, standard pin fields, I2C pin fields, HDMI pin fields, and BCM21664 write-access lock registers.
- `enum bcm281xx_pin_type` classifies pins as standard, I2C, HDMI, or unknown. Static `std_pin`, `i2c_pin`, and `hdmi_pin` objects are referenced through `pinctrl_pin_desc.drv_data`.
- `struct bcm281xx_pin_function` names a mux function and its valid groups.
- `enum bcm281xx_pinctrl_type` distinguishes BCM281xx from BCM21664 register behavior.
- `struct bcm281xx_pinctrl_info` is OF match data containing pins, functions, and regmap configuration.
- `struct bcm281xx_pinctrl_data` is runtime driver state with device pointer, mapped base, regmap, and selected info.
- `BCM281XX_PIN_DESC()` builds pin descriptors. BCM281xx defines pins 0 through 267; BCM21664 defines pins 0 through 154.
- Function tables expose `alt1` through `alt4` for BCM281xx and `alt1` through `alt6` for BCM21664.
- `bcm281xx_pinctrl_ops`, `bcm281xx_pinctrl_pinmux_ops`, and `bcm281xx_pinctrl_pinconf_ops` bind the driver to the pinctrl core.

## Control flow

The driver is registered with `builtin_platform_driver_probe()`. Device-tree matches on `brcm,bcm11351-pinctrl` or `brcm,bcm21664-pinctrl` select the appropriate `struct bcm281xx_pinctrl_info`. Probe maps the MMIO resource, initializes an MMIO regmap with the variant-specific config, fills the dynamic fields of `bcm281xx_pinctrl_desc`, optionally locks all BCM21664 pins, and registers the pinctrl device with devm pinctrl registration.

Groups are one-to-one with pins: group count equals `npins`, group name is the pin name, and group pins returns the selected pin number. Pinmux set computes `offset = 4 * pin`, optionally unlocks a BCM21664 pin, writes the function selector into `BCM281XX_PIN_REG_F_SEL_MASK`, and relocks the pin for BCM21664.

Pinconf set dispatches by pin type. Standard pins support Schmitt input, bias disable/pull-up/pull-down, slew rate, input enable, and even drive strengths from 2 to 16 mA. BCM281xx I2C pins support pull-up strength from a fixed Ohm map, bias disable, slew rate, and input enable. BCM21664 I2C pins use standard register bits but support only pull-up/none, slew, and input enable. HDMI pins support slew mode and input enable. The getter currently returns `-ENOTSUPP`.

## Dependencies

The file depends on Linux init, IO mapping, OF match, platform device, regmap MMIO, seq_file, slab, generic pinconf, pinctrl, pinmux, and local pinctrl core/utils headers. The relevant build dependencies are selected by `PINCTRL_BCM281XX` in `Kconfig`: `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.

## Integration points

Device-tree compatible strings are `brcm,bcm11351-pinctrl` and `brcm,bcm21664-pinctrl`. Kconfig enables this driver through `PINCTRL_BCM281XX`, and the Broadcom Makefile builds it as `pinctrl-bcm281xx.o`. Device-tree pin configuration is parsed by `pinconf_generic_dt_node_to_map_pin`, so each pin node maps to a single-pin group.

## Risks

Pin numbers must stay in the exact PADCTRLREG order because register offsets are derived as `4 * pin`. Incorrect `drv_data` pin type assignments route generic pinconf parameters to the wrong register layout. BCM21664 lock/unlock sequencing is required around writes; failures can leave pins unlocked or prevent configuration. Drive strength and I2C pull-up validation are strict and return `-EINVAL` for unsupported arguments. Pinconf get is unimplemented, so users requiring readback cannot rely on this driver.

## Test/build signals

Build signals include successful compilation when `CONFIG_PINCTRL_BCM281XX=y` and availability under `ARCH_BCM_MOBILE` or `COMPILE_TEST`. Runtime probe should validate OF match data, MMIO resource mapping, regmap initialization, optional BCM21664 lock-all success, and pinctrl registration. Functional tests should set each alternate function range, exercise standard/I2C/HDMI pinconf writes, verify rejected invalid drive strengths and I2C pull-up values, and confirm BCM21664 lock/unlock register writes around mux and config operations.
