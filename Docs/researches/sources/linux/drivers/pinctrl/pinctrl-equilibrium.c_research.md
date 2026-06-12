# Research: sources/linux/drivers/pinctrl/pinctrl-equilibrium.c

## Purpose
This driver supports Intel LGM/Equilibrium SoC pinctrl and GPIO banks. It discovers pin banks from firmware, builds pin groups and mux functions from device-tree child nodes, exposes pad configuration, registers generic GPIO chips, and optionally wires GPIO banks into IRQ domains.

## Important APIs/Data Structures
- `struct eqbr_pinctrl_drv_data`, `struct eqbr_pin_bank`, `struct eqbr_gpio_ctrl`, and `struct gpio_irq_type` are declared in the companion header and drive all runtime state.
- `eqbr_irq_chip` defines mask, unmask, ack, mask-ack, and type programming for GPIO IRQs.
- `eqbr_pctl_ops`, `eqbr_pinmux_ops`, and `eqbr_pinconf_ops` hook generic pinctrl/pinmux/pinconf helpers with driver-specific register programming.
- DT-driven helper operations in `funcs_utils()` count/add functions and count/add function group lists.

## Control Flow
`eqbr_pinctrl_probe()` allocates state, maps the pinctrl resource, discovers banks/controllers with `pinbank_probe()`, registers pinctrl with `pinctrl_reg()`, then registers GPIO controllers with `gpiolib_reg()`. Pin bank probing walks available nodes named `gpio`, reads `gpio-ranges`, computes per-bank pin base/count, and reads the available-pin bitmap. Pinctrl registration creates synthetic pin descriptors named `io-N`, registers and initializes the controller, then builds groups and functions from DT child nodes using `groups`, `pins`, `pinmux`, and `function` properties. Pinmux writes per-pin mux IDs into the bank pad mux register after validating bank membership and availability. Pinconf reads/writes pull-up, pull-down, open-drain, drive strength, slew rate, and output enable. GPIO registration initializes `gpio_generic_chip`, configures optional chained IRQ handling, and registers each bank.

## Dependencies
- Platform MMIO, OF address/IRQ parsing, pinctrl generic helpers, pinmux generic helpers, pinconf, gpio generic chip, irqdomain/chained IRQ infrastructure, and raw spinlocks.
- Compatible string is `intel,lgm-io`.
- Requires firmware `gpio` nodes with address resources, IRQs, and `gpio-ranges`; pinctrl child nodes provide groups/functions.

## Integration Points
- Pinctrl functions and groups are not static C tables; they are built dynamically from DT properties.
- GPIO controllers map back to pin banks and share pin numbers with pinctrl through firmware ranges.
- Optional `interrupt-controller` on a GPIO node enables chained IRQ setup for that bank.
- GPIO output-enable pinconf delegates to the bank's GPIO chip direction callback.

## Risks
- `gpiolib_reg()` calls `gpio_generic_chip_init()` twice in sequence with the same config, which looks redundant and could mask future side effects.
- `pinbank_probe()` ignores the return value from `pinbank_init()`, so malformed bank metadata may be carried forward.
- The driver searches all available nodes named `gpio`, not only children under the pinctrl node, which can overmatch in complex device trees.
- Dynamic DT parsing requires `groups`, `pins`, `pinmux`, and `function` properties to be internally consistent.
- Pin availability is enforced by `REG_AVAIL`; invalid DT pin IDs fail at runtime.

## Test/Build Signals
- Build requires GPIO generic, OF, pinctrl, pinmux, pinconf, IRQ, and platform support.
- Runtime validation should check bank discovery from `gpio-ranges`, synthetic pin naming, DT group/function creation, mux programming, pinconf read/write, gpiochip registration, GPIO value/direction through generic chip, optional IRQ type/mask/ack paths, and error handling for invalid pin IDs or unavailable pins.
