# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson8.c

## Purpose

This file describes pinctrl data for Amlogic Meson8 and Meson8m2 SoCs. It enumerates CBUS and AO-bank pins, first-generation mux groups, functions, bank register layouts, compatible strings, and a built-in platform driver that delegates to the common Meson core.

## Important APIs/Data Structures

- `meson8_cbus_pins` and `meson8_aobus_pins` provide pin descriptors for the main and always-on domains.
- Large `*_pins` arrays define mux group membership for storage, UART, I2C, PWM, audio, SD/eMMC, Ethernet, and other functions.
- `meson8_cbus_groups` and `meson8_aobus_groups` are first-generation mux group tables built with `GROUP()` and `GPIO_GROUP()`.
- `meson8_cbus_functions` and `meson8_aobus_functions` expose selectable function names and their groups.
- `meson8_cbus_banks` and `meson8_aobus_banks` describe register offsets for pull, direction, output, and input bits.
- `meson8_cbus_pinctrl_data` and `meson8_aobus_pinctrl_data` are the match data objects consumed by `meson_pinctrl_probe()`.

## Control Flow

- OF matching selects CBUS or AO data for `amlogic,meson8-*` and `amlogic,meson8m2-*` compatible strings.
- The built-in `meson8_pinctrl_driver` calls `meson_pinctrl_probe()`.
- The common core maps resources from the GPIO child node and registers pinctrl and GPIO devices.
- CBUS muxing uses `meson8_pmx_ops` directly; AO-bank probing additionally runs `meson8_aobus_parse_dt_extra()` to reuse the pull regmap as pull-enable.
- Function selection sets first-generation mux bits while clearing conflicting groups sharing the same pin.

## Dependencies

- Shared Meson core definitions from `pinctrl-meson.h`.
- First-generation pinmux macros and operations from `pinctrl-meson8-pmx.h`.
- Linux pinctrl pin descriptors and platform-driver registration.

## Integration Points

- Device trees bind to `amlogic,meson8-cbus-pinctrl`, `amlogic,meson8-aobus-pinctrl`, `amlogic,meson8m2-cbus-pinctrl`, or `amlogic,meson8m2-aobus-pinctrl`.
- Peripheral drivers reference the function/group names in pinctrl states.
- The common GPIO chip is created per matched domain, with bank register descriptors determining GPIO behavior.
- AO-bank register layout integrates through `meson8_aobus_parse_dt_extra()`.

## Risks

- Meson8 and Meson8m2 share the same data objects in this file; any silicon difference not represented here would be invisible to the driver.
- First-generation mux groups must preserve GPIO as function selector zero for `meson8_pmx_ops`.
- Bank IRQ ranges are recorded but the common Meson core does not implement IRQ support in this file subset.
- Incorrect AO resource assumptions can break pull-enable because AO pull and pull-enable share one regmap.

## Test/Build Signals

- Build signal: this built-in platform driver must link with `pinctrl-meson.c` and `pinctrl-meson8-pmx.c`.
- Probe signal: compatible strings should bind to `meson8-pinctrl`.
- Runtime signal: CBUS and AO domains should each expose their expected pin groups and GPIO banks through pinctrl/gpiolib.
- DT signal: pinctrl states for Meson8 boards must use group names present in the CBUS or AO tables.
