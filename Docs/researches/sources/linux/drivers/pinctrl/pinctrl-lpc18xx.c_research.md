# Research: sources/linux/drivers/pinctrl/pinctrl-lpc18xx.c

## Purpose

This built-in platform driver controls the NXP LPC18xx/LPC43xx System Control Unit pinmux and pin configuration registers. It models a large static pin/function table, handles special analog, USB1, and I2C0 pins, and exposes a custom pinconf parameter for routing GPIO pins to the pin interrupt controller.

## Important APIs/Data Structures

- `struct lpc18xx_scu_data` stores the pinctrl device, SCU MMIO base, input clock, and dynamically built function-to-group map.
- `struct lpc18xx_pin_caps` describes each pin's SCU register offset, eight possible mux functions, analog capability, and pin type.
- `lpc18xx_pins` is the static descriptor list for normal port pins and special pins such as `clk0`, `usb1_dm`, `i2c0_scl`, and `i2c0_sda`.
- `lpc18xx_params` adds `nxp,gpio-pin-interrupt` as `PIN_CONFIG_GPIO_PIN_INT`.
- `lpc18xx_pmx_ops`, `lpc18xx_pctl_ops`, and `lpc18xx_pconf_ops` provide muxing, group enumeration, and pinconf get/set behavior.

## Control Flow

Probe allocates state, maps the SCU resource, obtains and enables the input clock, builds function-to-group arrays by scanning every pin for each function, stores driver data, and registers the pinctrl descriptor. Pin groups are one pin each. Mux setting checks special USB1 and I2C0 pins first, configures analog ADC/DAC pins through analog enable registers when requested, otherwise finds the requested function index in the pin's eight-function table and writes that index into the SCU mode field. Pinconf get/set dispatches by pin type: I2C0 and USB1 use special shared registers and bit layouts, while normal pins use bias, input, Schmitt, slew, high-drive strength, and GPIO pin interrupt routing helpers.

## Dependencies

The file depends on platform MMIO, a clock resource, OF compatible `nxp,lpc1850-scu`, pinctrl core, generic pinconf helpers, `pinctrl-utils`, and raw MMIO access. GPIO interrupt routing depends on pinctrl GPIO ranges registered elsewhere, because `lpc18xx_pin_to_gpio()` searches the pinctrl core for a GPIO range containing the selected pin.

## Integration Points

It registers as a built-in platform driver with `builtin_platform_driver()` and suppresses bind attributes. Device tree pinctrl clients use generic pin-level DT maps. GPIO interrupt clients can use `nxp,gpio-pin-interrupt` to program the SCU PINTSEL registers. Clock management is integrated through `devm_clk_get()` and `clk_prepare_enable()`.

## Risks

The driver enables the clock during probe and does not show a remove path that disables it, which is acceptable for a built-in suppress-bind driver but important if lifecycle assumptions change. The function map builder indexes `lpc18xx_pins` by array position, while `lpc18xx_valid_pin_function()` expects that same position rather than the pin number; this is intentional but easy to misuse. Analog muxing writes a fixed config value that disables bias/input, so changes around analog pins need hardware validation. GPIO pin interrupt routing depends on a valid GPIO range; without one, the custom config returns `-ENOTSUPP`.

## Test/Build Signals

Build signals include successful built-in compilation with clock and pinctrl support. Runtime probe requires an MMIO resource and clock. Functional checks should cover generic DT pin muxing, special USB1 and I2C0 configs, ADC/DAC analog enable paths, supported high-drive strengths of 4/8/14/20, unsupported pinconf rejection, and PINTSEL programming for all eight GPIO pin interrupt slots.
