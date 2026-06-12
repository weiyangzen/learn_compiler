# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx1-core.c

## Purpose

This file is the shared pinctrl core for legacy i.MX1/i.MX21/i.MX27-style IOMUX controllers. These controllers use port-strided registers with one-bit and two-bit fields for GPIO use, direction, function, output config, input config, and pull-up enable.

## Important APIs/Data Structures

`struct imx1_pinctrl` stores device, registered pinctrl device, MMIO base, and SoC info. Register offsets include `MX1_DDIR`, `MX1_OCR`, `MX1_ICONFA`, `MX1_ICONFB`, `MX1_GIUS`, `MX1_GPR`, and `MX1_PUEN`. Mux-field macros decode `mux_id` values in `struct imx1_pin`.

The exported entry point is `imx1_pinctrl_core_probe()`. Core callbacks include `imx1_dt_node_to_map()`, `imx1_pmx_set()`, `imx1_pinconf_get()`, `imx1_pinconf_set()`, and DT parsing helpers for functions/groups.

## Control Flow

Probe validates SoC pin tables, maps the controller memory resource, fills a static `pinctrl_desc`, parses DT child function/group nodes, registers the pinctrl device, and populates OF subdevices. DT group parsing reads `fsl,pins` triplets of pin ID, mux ID, and config.

Selecting a mux decodes each pin's mux ID, writes GPIO-in-use and direction bits, then either writes GPIO output/input configuration or alternate-function selection. Pin configuration currently reads/writes the pull-up-enable bit.

## Dependencies

This file depends on platform resources, OF child traversal, MMIO accessors, pinctrl/pinmux/pinconf frameworks, and the data structures from `pinctrl-imx1.h`.

## Integration Points

`pinctrl-imx1.c` and `pinctrl-imx27.c` pass SoC pin arrays into `imx1_pinctrl_core_probe()`. Device-tree function/group nodes provide runtime group definitions. The generic pinctrl core calls these ops for mapping, muxing, and config application.

## Risks

The code has a visible duplicated `np);` token in the error path of `imx1_dt_node_to_map()`, which is a build risk if present in the compiled source. `imx1_pinctrl_parse_functions()` uses a static `grp_index`, which can retain state across multiple probes. DT parse errors other than `-ENOMEM` may be ignored in parent loops. Register writes are read-modify-write without a local spinlock, so concurrent pin changes rely on pinctrl serialization.

## Test/Build Signals

Build signals include `CONFIG_PINCTRL_IMX1_CORE`, `CONFIG_PINMUX`, and `CONFIG_PINCONF`. Runtime signals are successful parsing of `fsl,pins` triplets, debugfs showing GPIO/function/direction fields, and observed writes to the expected port-strided registers.
