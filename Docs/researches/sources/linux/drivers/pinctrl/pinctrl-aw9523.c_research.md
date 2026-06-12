# Research: sources/linux/drivers/pinctrl/pinctrl-aw9523.c

## Purpose
This driver supports the Awinic AW9523B I2C GPIO expander as a pin controller, GPIO controller, optional interrupt controller, and PWM/GPIO mux provider. It initializes the chip into safe GPIO-input defaults, exposes 16 pins, and integrates register access through regmap.

## Important APIs/Data Structures
- `struct aw9523` holds the device, regmap, I2C mutex, reset GPIO, optional VIO regulator status, pinctrl device, gpio chip, and optional IRQ state.
- `struct aw9523_irq` stores an IRQ bus mutex and cached GPIO state for change detection.
- `aw9523_pins` defines 16 single-pin groups named `gpio0` through `gpio15`.
- `aw9523_pmx` exposes two functions, `pwm` and `gpio`; ordering is semantically tied to hardware bit values.
- `aw9523_pinctrl_ops`, `aw9523_pinmux_ops`, `aw9523_pinconf_ops`, `aw9523_irq_chip`, and `aw9523_regmap` are the core Linux framework descriptors.

## Control Flow
`aw9523_probe()` allocates state, obtains the reset GPIO, creates the I2C regmap, enables optional `vio`, initializes locking, resets and validates the chip ID, fills the pinctrl descriptor, initializes the gpiochip, optionally initializes nested IRQ support, registers pinctrl, then registers the GPIO chip. Pinmux writes `AW9523_REG_PORT_MODE()` bits to choose PWM or GPIO. Pinconf maps generic bias, direction, level, and drive-mode parameters to AW9523 registers, with open-drain limited to port 0 and port 1 effectively push-pull. GPIO value reads choose input or output state based on current direction. IRQ handling reads both input ports, compares against `cached_gpio`, and dispatches mapped nested IRQs for changed bits.

## Dependencies
- I2C, regmap, regulator, GPIO descriptor, gpiochip, pinctrl, pinmux, pinconf, IRQ, mutex, and device property APIs.
- Device-tree compatible `awinic,aw9523-pinctrl`; I2C ID `aw9523_i2c`.
- A board reset GPIO named `reset` is required by probe; `vio` is optional.

## Integration Points
- Registers as an `i2c_driver` named `aw9523-pinctrl`.
- Exposes pinctrl groups and generic pinconf parsing through `pinconf_generic_dt_node_to_map_pin`.
- Exposes a sleeping gpiochip with get/set multiple and `gpiochip_generic_config`.
- If the device has an IRQ and `interrupt-controller`, attaches a nested threaded GPIO IRQ domain.

## Risks
- `aw9523_pmx_set_mux()` computes the register using a modulo pin value, so port selection must remain consistent with the macro semantics.
- Input-state registers are marked precious because reads clear interrupt status; accidental reads can affect IRQ behavior.
- IRQ type support accepts only none or both-edge, while software change detection handles both transitions.
- Reset and chip-ID validation are mandatory; boards without a usable reset line or with power sequencing quirks may fail probe.
- Regmap locking is disabled and driver-owned mutexes must consistently guard I2C transactions.

## Test/Build Signals
- Build requires the I2C/regmap/gpio/pinctrl/regulator/IRQ framework symbols selected by the driver Kconfig.
- Runtime signals include successful chip ID `0x23`, pinctrl registration, GPIO chip registration, PWM/GPIO mux changes, generic pinconf get/set, multi-GPIO reads/writes, optional IRQ masking/unmasking, and clean remove behavior when `vio` cannot be disabled.
