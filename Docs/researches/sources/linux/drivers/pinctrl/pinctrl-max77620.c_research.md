# Research: sources/linux/drivers/pinctrl/pinctrl-max77620.c

## Purpose

This file implements pinctrl, pinmux, and pin configuration support for MAX77620/MAX20024 PMIC GPIO pins. It handles alternate functions, pull settings, push-pull/open-drain drive selection, and active/suspend Flexible Power Sequencer settings for GPIO1 through GPIO3.

## Important APIs/Data Structures

- `struct max77620_pctrl_info` stores device state, parent regmap, pins, groups, functions, per-pin drive state, and per-pin FPS active/suspend config.
- `struct max77620_pin_function` maps function names to a mux option value.
- `struct max77620_pingroup` maps each GPIO group to the one alternate function it supports.
- `struct max77620_fps_config` caches active and suspend FPS source, power-up slot, and power-down slot values.
- `max77620_cfg_params` defines custom DT properties such as `maxim,active-fps-source` and `maxim,suspend-fps-power-down-slot`.

## Control Flow

Probe inherits the parent firmware node, gets the parent `struct max77620_chip`, initializes static descriptor pointers and FPS cache fields to `-1`, sets the descriptor name, and registers pinctrl. Mux setting permits GPIO for all groups and permits one alternate function per group by updating `MAX77620_REG_AME_GPIO`. Pinconf get reads cached drive state or PMIC pull registers. Pinconf set updates drive bits in per-GPIO config registers, pull-up/pull-down enable registers, or FPS registers. Active FPS params are applied immediately; suspend FPS params are cached and then applied from the suspend callback, while active values are restored on resume.

## Dependencies

The driver depends on MAX77620 MFD parent state, PMIC register definitions from `linux/mfd/max77620.h`, regmap, platform device IDs, generic firmware property handling, pinctrl core, pinconf, pinmux, and optional PM sleep support.

## Integration Points

The platform device IDs are `max77620-pinctrl` and `max20024-pinctrl`. Device tree or other firmware properties map through generic pinconf plus the file's custom Maxim properties. PM integration is through `dev_pm_ops`, which applies cached FPS settings during system suspend and resume. Register access is entirely through the parent PMIC regmap.

## Risks

The mux function selector is compared directly to `MAX77620_PINMUX_*` enum values; this works because function array order currently matches those enum values. If the function array is reordered, muxing will break. `max77620_pinconf_get()` reports drive type from cached state only, so it may not reflect hardware defaults before any set call. In the suspend FPS config branch, values are cached but not written immediately, which is intentional for PM behavior but can surprise callers expecting a set operation to touch hardware at once. FPS settings are valid only for GPIO1 through GPIO3 and return `-EINVAL` elsewhere.

## Test/Build Signals

Build signals include compilation with MAX77620 MFD, regmap, pinctrl, and PM sleep configurations. Runtime tests should verify pinctrl registration for both platform IDs, alternate function validation per GPIO, pull-up/pull-down register updates, drive mode get/set behavior, active FPS immediate writes, suspend/resume FPS writes, and rejection of FPS properties on unsupported GPIOs.
