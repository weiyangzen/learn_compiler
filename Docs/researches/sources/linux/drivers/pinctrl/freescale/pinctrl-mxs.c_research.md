# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-mxs.c

## Purpose
This is the common pinctrl, pinmux, and group pinconf implementation for Freescale/NXP MXS-family controllers such as i.MX23/i.MX28. SoC-specific files supply register offsets and pin descriptors; this file parses device tree groups and drives mux, voltage, drive-strength, and pull settings through MXS register blocks.

## Important APIs/Data Structures
`struct mxs_pinctrl_data` stores the device, `pinctrl_dev`, MMIO base, and `struct mxs_pinctrl_soc_data`. The exported entry point is `mxs_pinctrl_probe()`. Core operations are grouped in `mxs_pinctrl_ops`, `mxs_pinmux_ops`, and `mxs_pinconf_ops`. Device tree pin data is stored as dynamically allocated `struct mxs_function` and `struct mxs_group` arrays inside the supplied SoC data.

## Control Flow
`mxs_pinctrl_probe()` allocates driver data, maps the controller MMIO resource with `of_iomap()`, fills `mxs_pinctrl_desc`, and calls `mxs_pinctrl_probe_dt()`. DT parsing counts child nodes, skips GPIO child controllers, creates functions from contiguous mux group nodes with `reg`, and creates pure config groups from nodes without `reg`. `mxs_dt_node_to_map()` converts pinctrl client nodes into mux and/or config maps. At runtime, `mxs_pinctrl_set_mux()` writes mux selectors per pin, and `mxs_pinconf_group_set()` writes drive, voltage, and pull registers.

## Dependencies
The file depends on pinctrl core, pinmux, generic pinconf interfaces, OF helpers, MMIO accessors, and definitions from `pinctrl-mxs.h`. Register programming uses MXS SET/CLR address aliases and register offsets supplied by the SoC data.

## Integration Points
SoC drivers call `mxs_pinctrl_probe()` with populated `mxs_pinctrl_soc_data`. Device tree consumers provide `fsl,pinmux-ids`, optional `reg`, and optional `fsl,drive-strength`, `fsl,voltage`, and `fsl,pull-up` properties. GPIO child nodes are recognized by `fsl,imx23-gpio` and `fsl,imx28-gpio` and skipped during pinctrl function parsing.

## Risks
Function grouping assumes nodes with the same function name are contiguous; the driver only warns if this is violated and later groups may be unusable. Pin config is cached per group as one byte, so `group_get` reports the last applied config rather than reading hardware. Single-pin pinconf get/set returns `-ENOTSUPP`. Resource cleanup uses manual `iounmap()` only on probe failure because the mapping is from `of_iomap()`.

## Test/Build Signals
Build success requires this file and each MXS SoC file to agree on `pinctrl-mxs.h` structures. Runtime signals include no "no group is defined" or "dt probe failed" errors, successful pinctrl registration, valid debugfs group/function listings, and observable mux/pull/drive changes from DTS states.
