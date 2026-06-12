# Research: sources/linux/drivers/pinctrl/pinctrl-stmfx.c

## Purpose

`pinctrl-stmfx.c` is the pinctrl/GPIO driver for the STMicroelectronics STMFX multi-function expander. It exposes up to 24 expander pins through pinctrl and gpiolib, supports generic pin configuration for bias, drive mode, and output level, handles nested GPIO interrupts from the STMFX parent IRQ, enables the required MFD functions, and backs up GPIO/IRQ state for suspend/resume.

## Important APIs and Data Structures

- `stmfx_pins[]` defines 16 normal GPIO pins and 8 alternate GPIO pins.
- `struct stmfx_pinctrl` stores the parent `struct stmfx`, pinctrl descriptor/device, gpio chip, IRQ register caches, valid GPIO mask, IRQ lock, and PM backup arrays.
- GPIO callbacks are `stmfx_gpio_get()`, `stmfx_gpio_set()`, direction get/input/output.
- Pinconf callbacks are `stmfx_pinconf_get()`, `stmfx_pinconf_set()`, and debug output, exposed through `stmfx_pinconf_ops`.
- Pinctrl groups are intentionally absent; `stmfx_pinctrl_ops` uses `pinconf_generic_dt_node_to_map_pin` for per-pin DT config.
- IRQ support is provided by `stmfx_pinctrl_irq_chip` plus the threaded parent handler `stmfx_pinctrl_irq_thread_fn()`.

## Control Flow

Probe obtains the parent STMFX MFD object, requires a `gpio-ranges` property to describe available pins, fetches the platform IRQ, registers and enables pinctrl, sets up a sleeping gpiochip, attaches nested threaded IRQ metadata, adds the gpiochip, enables STMFX GPIO/ALTGPIO functions according to available ranges, and requests the parent threaded IRQ.

GPIO operations translate a pin offset into one of three 8-bit register banks. Direction uses `GPIO_DIR` where set means output. Setting output value writes to `GPO_SET` or `GPO_CLR`, and reading uses `GPIO_STATE`.

Pinconf interprets STMFX `GPIO_TYPE` and `GPIO_PUPD` differently depending on direction. Supported generic configs are bias disable, pull-up, pull-down, open-drain, push-pull, and output level. Setting `PIN_CONFIG_LEVEL` switches the line to output with the requested value.

IRQ masking and type changes update cached `IRQ_GPI_SRC`, `IRQ_GPI_EVT`, and `IRQ_GPI_TYPE` values under `irq_bus_lock`. Bus sync writes all three cache arrays to hardware and resolves both-edge triggers by reading the current GPIO level before programming polarity.

The parent IRQ thread reads pending bits, temporarily disables GPI sources, dispatches nested IRQs for set bits, toggles both-edge polarity where needed, then restores the source mask. Suspend saves GPIO state, direction, type, and pull registers; resume restores direction/type/pull/output state and IRQ configuration.

## Dependencies

- STMFX MFD core and register definitions from `linux/mfd/stmfx.h`.
- Regmap access to STMFX registers.
- Pinctrl, generic pinconf/pinmux headers, gpiolib, and nested GPIO IRQ framework.
- Platform IRQ and Device Tree `gpio-ranges`.
- PM sleep support when enabled.

## Integration Points

- The compatible string is `st,stmfx-0300-pinctrl`.
- The parent MFD supplies `struct stmfx`, regmap, and function enable/disable APIs.
- `gpio-ranges` drives which alternate GPIO ranges are enabled; pins 16 and 20 are probed to enable low/high ALTGPIO functions.
- IRQ consumers attach through the gpiochip IRQ domain while the driver owns the parent threaded IRQ.
- Generic pinconf DT nodes map directly to pin names rather than custom groups/functions.

## Risks

- Missing `gpio-ranges` is a hard probe failure, and incorrect ranges can enable the wrong STMFX function set.
- IRQ cache state is authoritative during bus-locked updates; failed regmap bulk writes in sync unlock are not checked.
- Both-edge emulation depends on reading the current GPIO value over a sleeping bus outside atomic context.
- The code path for non-both-edge type clearing uses `pctl->irq_toggle_edge[reg] &= mask`, which preserves only the current bit rather than clearing it from the mask; this deserves review against intended IRQ state behavior.
- PM restore writes saved output states through `GPO_SET`, so low outputs may rely on earlier retained or cleared state rather than a symmetric clear path.

## Test and Build Signals

- Build should cover MFD STMFX, regmap, gpiochip IRQ, generic pinconf, and PM APIs.
- Probe logs include the number of GPIOs made available from the valid mask.
- Runtime tests should cover normal and alternate GPIO ranges, input/output direction, pinconf readback, output level config, edge and level IRQs, both-edge toggling, and suspend/resume restoration.
- DT validation should include the required compatible, parent IRQ, and `gpio-ranges` entries.
