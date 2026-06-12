# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-cs42l43.c

## Purpose
This file implements the Cirrus Logic CS42L43 pinctrl and GPIO driver. It exposes muxing for GPIO, SPDIF, IRQ, microphone shutter, and speaker shutter functions, supports drive-strength and debounce pin configuration, and registers a three-line GPIO chip for GPIO1-GPIO3.

## Important APIs/Data Structures
`struct cs42l43_pin` stores the GPIO chip, device, regmap, and shutter-lock state. `struct cs42l43_pin_data` is attached to each `pinctrl_pin_desc` and records drive-strength register fields. Static pin/group/function arrays define 15 pins, eight groups, and five mux functions. The driver registers `pinctrl_ops`, `pinmux_ops`, `pinconf_ops`, `pinctrl_desc`, `gpio_chip`, and a platform-driver ID table for `cs42l43-pinctrl`.

## Control Flow
Probe gets the parent `struct cs42l43`, initializes pinctrl and gpiochip state, optionally rehomes the fwnode to a `pinctrl` child node, enables runtime PM, registers pinctrl, then registers the GPIO chip. Mux selection writes either `CS42L43_GPIO_FN_SEL` or `CS42L43_SHUTTER_CONTROL`, rejecting shutter writes when hardware locking is active. GPIO direction/value paths resume the device before regmap access. Pinconf get/set handles drive strength for all pins and debounce only for the three GPIO pins.

## Dependencies
The file depends on the CS42L43 MFD core/register headers, regmap, runtime PM, gpiolib, pinctrl, generic pinconf, and optional OF fwnodes. It requires the parent MFD to provide `cs42l43->regmap`, device fwnode, and hardware-lock state.

## Integration Points
The parent MFD creates a `cs42l43-pinctrl` platform device. Device-tree pinctrl states can use generic parsing through `pinconf_generic_dt_node_to_map_all`. GPIO consumers use the registered gpiochip and pin range covering GPIO pins 0-2.

## Risks
Shutter muxing is blocked when `hw_lock` is set, so board states that request shutter functions can fail with `-EPERM`. Debounce polarity is easy to misread because the hardware bit is a deglitch bypass; the getter returns roughly 85 us when bypass is clear. Runtime PM failures propagate through GPIO operations. The group index is used in shutter bit calculations, so function/group compatibility must remain consistent.

## Test/Build Signals
Build with `CONFIG_PINCTRL_CS42L43` should compile the driver with MFD, gpiolib, pinmux, and pinconf enabled. Runtime validation includes successful `cs42l43-pinctrl` probe, GPIO get/set/direction tests under runtime PM, drive-strength set/get on several pins, debounce set/get on GPIO pins, and shutter mux failure when hardware lock is active.
