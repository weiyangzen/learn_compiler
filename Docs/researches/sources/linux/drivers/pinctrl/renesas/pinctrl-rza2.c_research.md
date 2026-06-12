# Research: sources/linux/drivers/pinctrl/renesas/pinctrl-rza2.c

## Purpose

`pinctrl-rza2.c` implements the combined GPIO and pin controller driver for Renesas RZ/A2 (`R7S9210`) SoCs. It registers a pinctrl device, parses Device Tree pinmux nodes into one dynamic group/function pair per node, programs RZ/A2 pin function select registers, and exposes all supported pins through one gpiochip.

The driver models 8 pins per port and, for the supported compatible string, 22 ports. Pin names run from `P0_0` through `PM_7`, with port `I` intentionally absent in the alphabetic naming sequence.

## Important APIs and Data Structures

- `DRIVER_NAME` is `pinctrl-rza2`.
- `RZA2_PINS_PER_PORT`, `RZA2_PIN_ID_TO_PORT()`, and `RZA2_PIN_ID_TO_PIN()` define pin numbering and unpack linear offsets.
- `MUX_PIN_ID_MASK`, `MUX_FUNC_MASK`, `MUX_FUNC_OFFS`, and `MUX_FUNC()` decode packed Device Tree `pinmux` cells where the low 16 bits are pin ID and the high 16 bits are the PSEL/function value.
- `port_names[]` maps port indexes to display names: `0..9`, `A..H`, `J..M`.
- `struct rza2_pinctrl_priv` holds device state: device pointer, MMIO base, pin descriptors, pinctrl descriptor/device, one GPIO range, total pin count, and a mutex used while adding generic groups/functions.
- Register offset macros define `PDR`, `PODR`, `PIDR`, `PMR`, `DSCR`, `PFS`, `PWPR`, `PFENET`, `PPOC`, `PHMOMO`, and `PCKIO`.
- Direction and protection constants include `RZA2_PDR_INPUT`, `RZA2_PDR_OUTPUT`, `RZA2_PDR_MASK`, `PWPR_B0WI`, `PWPR_PFSWE`, and `PFS_ISEL`.
- `rza2_gpio_names[]` is the fixed pin-name array used by both the pin descriptors and gpiochip names.
- `chip`, `rza2_pinctrl_ops`, and `rza2_pinmux_ops` connect the driver to gpiolib, pinctrl, and pinmux core APIs.

## Control Flow

`rza2_pinctrl_init()` registers the platform driver at `core_initcall` time. `rza2_pinctrl_probe()` allocates state, maps the MMIO resource, initializes the mutex, stores driver data, computes `npins` from OF match data times eight pins per port, fills `pinctrl_desc`, and calls `rza2_pinctrl_register()`.

`rza2_pinctrl_register()` allocates one pin descriptor per pin, assigns names from `rza2_gpio_names[]`, registers and enables the pinctrl device, then calls `rza2_gpio_register()`.

`rza2_gpio_register()` configures the static gpiochip instance for the device, parses `gpio-ranges`, verifies that the range begins at GPIO 0 and covers exactly `priv->npins`, registers the gpiochip with `devm_gpiochip_add_data()`, and adds the matching pinctrl GPIO range.

Device Tree map creation is handled by `rza2_dt_node_to_map()`. It requires a `pinmux` property in the node, counts entries, allocates pin and PSEL arrays, decodes each packed cell, registers one generic group named after the node, registers one generic function with the same name and the PSEL array as function data, and returns a single mux-group map.

`rza2_set_mux()` retrieves the selected generic group and function, then iterates the group's pins. For each pin, it logs the target port/pin and calls `rza2_set_pin_function()`. That helper moves the pin to high-impedance protection, temporarily switches to GPIO mode, disables PFS write protection, writes the PFS function value with interrupt select disabled, re-enables write protection, and finally switches the pin back to peripheral module mode.

GPIO direction and value paths operate through `PDR`, `PODR`, and `PIDR`. `rza2_chip_get_direction()` treats the hardware default high-impedance state as neither input nor output and forces input mode before reporting input.

## Dependencies

- Linux APIs: platform driver, OF matching/parsing, MMIO mapping, devm allocation, mutexes, gpiolib, pinctrl, pinmux, and phandle parsing.
- Local pinctrl internals: `../core.h` and `../pinmux.h` provide generic group/function helpers and pinctrl structures.
- Device Tree must provide compatible `renesas,r7s9210-pinctrl`, one memory resource, a matching `gpio-ranges` property, and pinmux nodes with packed `pinmux` cells.

## Integration Points

The OF match table currently supports `renesas,r7s9210-pinctrl` and stores match data `(void *)22`, meaning 22 ports and 176 pins. That match data directly controls `priv->npins`.

Pinctrl consumers select DT nodes that become same-name groups and functions. The function data is the PSEL array decoded from each node's `pinmux` property.

GPIO integration is a single gpiochip covering all pins. `pinctrl_add_gpio_range()` links GPIO offsets to pinctrl pin numbers, and `pinctrl_gpio_request/free` are used as gpiochip request/free callbacks.

Hardware integration is through the RZ/A2 PFC MMIO block. Mux programming requires the `PWPR` write-protection sequence before writing `PFS`, and GPIO mode/direction uses `PMR` and `PDR`.

## Risks

- `chip` is a file-scope mutable `struct gpio_chip`. The supported hardware likely has one controller instance, but multiple instances would share mutable label, parent, and `ngpio` fields.
- `rza2_dt_node_to_map()` does not validate that decoded pin IDs are less than `priv->npins` before registering the group; invalid DT data may fail later or program unintended registers.
- PFS write-protection sequencing is hardware-sensitive. Any ordering error in `rza2_set_pin_function()` could leave PFS registers locked or briefly expose an unintended pin state.
- The high-impedance default direction is coerced to input in `get_direction()`, which changes hardware state during what may appear to be a read-only query.
- `gpio-ranges` must exactly match the selected SoC pin count; board DTs with partial ranges are rejected.
- The fixed `rza2_gpio_names[]` array must remain at least as large as the matched pin count.

## Test and Build Signals

- Build coverage should include the RZ/A2 pinctrl driver with gpiolib, OF, and pinmux support.
- Probe-time signals include successful MMIO mapping, pinctrl registration and enablement, successful `gpio-ranges` parsing, gpiochip registration, and the final `Registered ports P0 - P%c` log.
- Device Tree tests should cover valid packed `pinmux` cells, missing `pinmux` properties, invalid `gpio-ranges`, and the supported `renesas,r7s9210-pinctrl` compatible.
- GPIO runtime tests should cover direction get/input/output, value set/get, and behavior when a pin starts in high-impedance state.
- Peripheral tests should verify that representative PSEL values program the expected PFS registers and that the PWPR lock state is restored after muxing.
