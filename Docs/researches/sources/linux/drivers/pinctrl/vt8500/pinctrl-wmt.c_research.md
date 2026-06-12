# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-wmt.c

## Purpose
This file implements the shared Wondermedia/WMT pinctrl and GPIO helper used by VT8500-family SoC-specific pinctrl drivers. It is not a standalone platform driver; board/SoC data is supplied through `struct wmt_pinctrl_data`, then `wmt_pinctrl_probe()` registers a Linux pinctrl device and a GPIO chip over the same MMIO bank register layout.

## Important APIs/Data Structures
The exported entry point is `wmt_pinctrl_probe(struct platform_device *pdev, struct wmt_pinctrl_data *data)`. Internal pinctrl callbacks implement `pinmux_ops`, `pinctrl_ops`, and `pinconf_ops`; GPIO callbacks are collected in `wmt_gpio_chip`. `enum wmt_func_sel` defines the supported functions: GPIO input, GPIO output, and alternate function. MMIO helpers `wmt_setbits()` and `wmt_clearbits()` perform relaxed read-modify-write operations against per-bank register offsets from `data->banks`.

## Control Flow
Device-tree pin states are parsed in `wmt_pctl_dt_node_to_map()`, which requires `wm,pins` and at least one of `wm,function` or `wm,pull`. It expands one or many function/pull values into mux and pinconf maps. `wmt_set_pinmux()` switches a pin between GPIO input, GPIO output, and alternate mode by manipulating enable and direction registers. Bias configuration is applied through `wmt_pinconf_set()`, which controls pull enable and pull polarity registers. Probe maps the register resource, installs SoC-provided pin metadata into the global descriptor, registers pinctrl, adds the GPIO chip, and adds a pin range tying GPIO offsets to pinctrl pins.

## Dependencies
The file depends on Linux pinctrl, pinmux, pinconf-generic, GPIO, platform device, OF, and MMIO APIs. It includes `pinctrl-wmt.h` for bank layout macros and `struct wmt_pinctrl_data`.

## Integration Points
SoC-specific vt8500 pinctrl drivers provide pin descriptors, groups, bank register offsets, and bank counts before calling `wmt_pinctrl_probe()`. Device tree consumers use WMT-specific properties (`wm,pins`, `wm,function`, `wm,pull`) that this driver translates into generic pinctrl maps. GPIO users enter through the registered `gpio_chip`, with direction changes routed back through pinctrl.

## Risks
`wmt_desc` is a static descriptor modified at probe time, so multiple simultaneous WMT pinctrl instances would share mutable descriptor state. Register accessors perform unlocked read-modify-write operations; concurrent pinconf/GPIO users could race at bit level if the wider pinctrl/GPIO framework does not serialize those paths. `NO_REG` handling protects absent registers, but invalid bank metadata from a caller can still drive out-of-range MMIO offsets.

## Test/Build Signals
Build coverage comes from SoC-specific drivers that call `wmt_pinctrl_probe()`. Runtime validation should include DT pin-state parsing, GPIO direction/value tests, alternate-function selection, and pull-up/pull-down/disable behavior on a board with known WMT bank registers.
