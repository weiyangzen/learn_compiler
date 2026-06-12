# Research: sources/linux/drivers/pinctrl/sunplus/sppctl.c

## Purpose

This file implements the Sunplus SP7021 pin controller and GPIO driver. It registers a platform driver for `sunplus,sp7021-pctl`, maps the controller's register windows, exposes GPIO operations, implements pin configuration and pinmux callbacks, parses Sunplus-specific device-tree pin data, and connects the static SP7021 pin/function tables to the Linux pinctrl framework.

## Important APIs and Data Structures

- `struct sppctl_gpio_chip`: private GPIO wrapper containing `gpioxt_base`, `first_base`, an embedded `gpio_chip`, and a spinlock protecting output-enable and related direction-sensitive state.
- Register access helpers such as `sppctl_first_readl()`, `sppctl_gpio_master_writel()`, `sppctl_gpio_oe_writel()`, and related `*_readl()`/`*_writel()` helpers: isolate offsets for FIRST, MASTER, OE, OUT, IN, inversion, and open-drain registers.
- Offset helpers `sppctl_get_reg_and_bit_offset()`, `sppctl_get_moon_reg_and_bit_offset()`, and `sppctl_prep_moon_reg_and_offset()`: convert pin numbers to register offsets and protected MOON/GPIO write values.
- Mux writers `sppctl_func_set()` and `sppctl_gmx_set()`: program fully-pinmux routing in MOON2 and group-pinmux routing in MOON1.
- GPIO callbacks: `sppctl_gpio_get_direction`, `sppctl_gpio_direction_input`, `sppctl_gpio_direction_output`, `sppctl_gpio_get`, `sppctl_gpio_set`, `sppctl_gpio_set_config`, and optional debug output.
- Pinconf callbacks: `sppctl_pin_config_get()` and `sppctl_pin_config_set()` support open-drain, level, GPIO output/inversion flags, and special IOP configuration via `SPPCTL_IOP_CONFIGS`.
- Pinmux callbacks: function enumeration, group enumeration, `sppctl_set_mux()`, and `sppctl_gpio_request_enable()`.
- Pinctrl callbacks: group lookup, group-pin retrieval, debug display, `sppctl_dt_node_to_map()`, and `pinctrl_utils_free_map`.
- Probe helpers: `sppctl_resource_map()`, `sppctl_gpio_new()`, `sppctl_group_groups()`, `sppctl_pinctrl_init()`, and `sppctl_probe()`.

## Control Flow

Probe starts in `sppctl_probe()`. It allocates `struct sppctl_pdata`, stores it as platform data, maps named resources `moon2`, `gpioxt`, `first`, and `moon1`, creates the GPIO chip, initializes the pinctrl device, and finally adds the GPIO range to pinctrl.

GPIO requests flow through the registered `gpio_chip`. Direction changes and output writes use the MOON-style protected write format: a mask bit is set in the upper half-word and the control value is placed in the lower half. `sppctl_first_master_set()` coordinates FIRST and MASTER bits so a line becomes fully-pinmux, digital GPIO, or IOP as requested.

Pinctrl setup calls `sppctl_group_groups()` to create a unified group list: GPIO pin groups first, then all group-pinmux groups from `sppctl_list_funcs`. Group selectors are mapped back to function/group indexes through `g2fp_maps`. `sppctl_set_mux()` then distinguishes fully-pinmux functions from group-pinmux functions; fully-pinmux routes a function to one GPIO selector, while group-pinmux sets every pin in the group to mux mode and writes the group selector value.

Device-tree parsing in `sppctl_dt_node_to_map()` handles three inputs. `sunplus,pins` is parsed as packed 32-bit cells containing pin number, type, function, and GPIO initial flags. Standard `function` plus `groups` strings are converted to mux maps. `sunplus,zerofunc` directly clears selected fully-pinmux or group-pinmux routes to no-map.

## Dependencies

The driver depends on Linux platform-device, OF, GPIO, pinctrl, pinmux, pinconf, debugfs sequence output, memory allocation, bitfield, overflow-safe allocation helpers, and MMIO access APIs. It includes `<dt-bindings/pinctrl/sppctl-sp7021.h>` for packed device-tree constants and uses `../pinctrl-utils.h` plus `../core.h` from the pinctrl subsystem. It depends on `sppctl.h` for register constants, enums, private data structures, and extern SP7021 data tables.

## Integration Points

The platform driver binds to `sunplus,sp7021-pctl`. Device-tree nodes must provide the four named MMIO resources expected by `sppctl_resource_map()`. Pinctrl clients use either packed `sunplus,pins`, string `function`/`groups`, or `sunplus,zerofunc` properties. GPIO consumers interact through the registered `gpio_chip`, and pinctrl/GPIO coordination is established by `pinctrl_add_gpio_range()`. The Makefile links this file with the SP7021 data table object that defines pins, GPIO names, fully-pinmux names, and functions.

## Risks

The packed `sunplus,pins` parser validates pin numbers but does not explicitly bounds-check `pin_func` before indexing `sppctl_list_funcs` for fully-pinmux entries, so malformed device-tree data can risk out-of-range access if binding validation does not catch it. `sppctl_dt_node_to_map()` performs direct register writes for `sunplus,zerofunc` while parsing maps, so parsing has hardware side effects before the framework applies a state. Register programming is sensitive to the hardware mask/control layout; shifting or offset mistakes can alter unrelated bits. Direction, inversion, and output state share registers, making the spinlock important for consistency. The unified group list relies on correct static table sizes and `g2fp_maps`; malformed data tables can make selectors point at the wrong function or group.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_PINCTRL_SPPCTL` and successful linking against `sppctl_sp7021.o` for all extern tables. Runtime probe should show all four named resources mapped, GPIO chip registration succeeding, pinctrl registration and `pinctrl_enable()` succeeding, and GPIO range attachment. Functional tests should exercise GPIO input/output, open-drain config, inversion flags, IOP mode, fully-pinmux mapping, group-pinmux mapping, `sunplus,zerofunc`, debugfs output when enabled, and invalid device-tree cells returning errors without leaking allocated maps.
