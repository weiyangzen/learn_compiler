# Research: sources/linux/drivers/pinctrl/pinctrl-max7360.c

## Purpose

This file implements pinctrl and pinmux support for the MAX7360 MFD GPIO/keypad device. It models eight ports, allows GPIO/PWM use on individual ports, and exposes a rotary encoder function for pins 6 and 7 through a parent regmap bit.

## Important APIs/Data Structures

- `struct max7360_pinctrl` stores the registered pinctrl device and descriptor.
- `max7360_pins` defines eight pinctrl pins named `PORT0` through `PORT7`.
- `max7360_groups` defines one group per port plus a `ROTARY` group covering pins 6 and 7.
- `max7360_functions` exposes `gpio`, `pwm`, and `rotary`.
- `max7360_set_mux()` is the only hardware-programming path and updates `MAX7360_REG_GPIOCFG`/`MAX7360_GPIO_CFG_RTR_EN` through the parent regmap.

## Control Flow

Probe obtains the parent MFD regmap, allocates private state, fills the pinctrl descriptor, reuses the parent device tree node for the child device, and registers the controller. Group and function accessors return static arrays. Mux setting treats GPIO and PWM as equivalent for register purposes; for groups whose first pin is 6 or higher, selecting `rotary` sets the rotary enable bit and selecting other functions clears it. Lower ports need no mux register changes.

## Dependencies

The driver depends on the MAX7360 MFD parent, its regmap, `linux/mfd/max7360.h` register definitions, platform device registration from the MFD, pinctrl core APIs, and optional OF generic pinconf map parsing.

## Integration Points

The platform driver name is `max7360-pinctrl`. It expects to run as an MFD subdevice and calls `device_set_of_node_from_dev()` so pinctrl phandles on the parent node resolve correctly. Clients integrate through pinctrl function/group selection, while the actual GPIO/PWM behavior is provided by other MAX7360 functionality outside this file.

## Risks

`max7360_set_mux()` decides whether a group affects the rotary bit by checking the first pin number, so using the `PORT6` or `PORT7` group with `rotary` can enable the global rotary pair even though the `ROTARY` group also exists. GPIO and PWM are indistinguishable at this mux layer, so consumers must rely on companion drivers for mode-specific behavior. The driver assumes the parent regmap is present and correctly initialized before the child probes.

## Test/Build Signals

Build signals include successful compilation with MAX7360 MFD definitions, regmap, platform, and pinctrl support. Runtime checks should verify parent regmap lookup, pinctrl registration using the parent OF node, static group/function enumeration, and `MAX7360_GPIO_CFG_RTR_EN` toggling when selecting rotary versus GPIO/PWM on pins 6 and 7.
