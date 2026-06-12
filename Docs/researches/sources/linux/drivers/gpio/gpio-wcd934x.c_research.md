# Research: sources/linux/drivers/gpio/gpio-wcd934x.c

## Purpose

This file provides GPIO control for Qualcomm WCD9340/WCD9341 audio codec devices. It exposes five GPIO pins through gpiolib and accesses the codec's direction and value registers through the parent device regmap.

## Important APIs/Data Structures

`struct wcd_gpio_data` stores the parent `struct regmap` and embedded `struct gpio_chip`. The hardware interface is reduced to `WCD_REG_DIR_CTL_OFFSET`, `WCD_REG_VAL_CTL_OFFSET`, `WCD934X_NPINS`, and the `WCD_PIN_MASK` helper. GPIO callbacks are `wcd_gpio_get_direction`, `wcd_gpio_direction_input`, `wcd_gpio_direction_output`, `wcd_gpio_get`, and `wcd_gpio_set`.

## Control Flow

Probe allocates private state, obtains the parent regmap with `dev_get_regmap`, initializes a dynamically based sleepable gpio chip, and registers it with `devm_gpiochip_add_data`. Direction reads inspect the direction register bit. Input direction clears the bit. Output direction sets the direction bit, then writes the initial value. Value get and set operate on the value-control register.

## Dependencies

The driver depends on platform devices, OF matching, gpiolib, regmap accessors, and a parent MFD or codec device that exposes a regmap. It marks the gpio chip `can_sleep` because regmap access may sleep depending on the underlying bus.

## Integration Points

The OF table matches `"qcom,wcd9340-gpio"` and `"qcom,wcd9341-gpio"`. The child platform device integrates with its parent by fetching the unnamed regmap. GPIO consumers see a five-line chip labelled with `dev_name(dev)`.

## Risks

`wcd_gpio_get` does not check the return value of `regmap_read`, so a failed read can return a value derived from an uninitialized local variable. Direction-output programming is not atomic with value setting, which may briefly expose an old output value. Probe fails with `-EINVAL` if the parent regmap is missing.

## Test/Build Signals

Build signals are `MODULE_DEVICE_TABLE(of, wcd_gpio_of_match)`, `module_platform_driver(wcd_gpio_driver)`, and `MODULE_DESCRIPTION("Qualcomm Technologies, Inc WCD GPIO control driver")`. Runtime checks should verify parent regmap discovery, five registered GPIOs, direction bit semantics, value update masks, and error propagation from direction-setting regmap calls.
