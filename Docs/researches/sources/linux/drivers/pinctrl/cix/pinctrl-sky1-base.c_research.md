# Research: sources/linux/drivers/pinctrl/cix/pinctrl-sky1-base.c

## Purpose
This file implements the reusable Cix Sky1 pinctrl base driver. It parses device-tree pinmux/config states, exposes one group per pin, programs mux/pull/drive-strength bits in per-pin MMIO registers, and exports a probe helper for the SoC-specific Sky1 driver.

## Important APIs/Data Structures
Register layout constants define four bytes per pin, mux bits `[8:7]`, pull bits `[6:5]`, and drive-strength bits `[3:0]`. `sky1_gpio_functions[]` exposes four generic functions, and `sky1_ds_table[]` maps drive-strength mA values to hardware indexes. The file consumes `struct sky1_pinctrl`, `struct sky1_pin_desc`, `struct sky1_pinctrl_group`, and `struct sky1_pinctrl_soc_info` from `pinctrl-sky1.h`. The main callbacks are `sky1_pctrl_ops`, `sky1_pmx_ops`, and `sky1_pinconf_ops`; the exported entry point is `sky1_base_pinctrl_probe()`.

## Control Flow
`sky1_base_pinctrl_probe()` validates SoC pin info, allocates private state and a dynamic `pinctrl_desc`, maps resource 0, copies pin descriptors, builds one group per pin, registers and initializes pinctrl, provides dummy states for dual default/sleep controllers, and enables pinctrl. Device-tree parsing walks child nodes, reads each `pinmux` cell, splits it into pin number and function number, validates function support for that pin, adds mux maps, and optionally adds group config maps. Mux setting writes the selected function to the pin's mux field. Pinconf group set handles bias disable/pull-up/pull-down and drive strength.

## Dependencies
The file depends on Linux pinctrl, generic pinconf parsing, platform MMIO mapping, OF helpers, direct `readl()`/`writel()` access, internal pinctrl helpers, and the Sky1 header for SoC data. Kconfig selects generic pinctrl/pinmux/pinconf support and MMIO availability.

## Integration Points
The SoC-specific Sky1 driver supplies `sky1_pinctrl_soc_info` and calls `sky1_base_pinctrl_probe()`. Device-tree states use `pinmux` cells where upper bits encode pin number and low two bits encode function. Pinctrl suspend/default handling is supported by `pinctrl_provide_dummies()` for separate active and sleep controllers.

## Risks
`sky1_ds_to_index()` silently falls back to the default drive-strength index for unknown values, so invalid drive strengths may not fail visibly. The parser sets `pctldev->num_functions` during DT processing, which is unusual and should be preserved carefully if refactored. Function validity depends on each pin descriptor's `nfunc`; bad SoC tables can reject valid states or allow invalid ones. The base driver has group config get/set only, not per-pin pinconf callbacks.

## Test/Build Signals
Build with `CONFIG_PINCTRL_SKY1_BASE` and `CONFIG_PINCTRL_SKY1` should compile and export the probe helper. Runtime validation includes successful resource mapping, correct group count equal to `info->npins`, successful parsing of `pinmux` plus generic config properties, mux writes to expected per-pin offsets, pull/drive-strength state checks, and default/sleep state transition tests for the dual-controller design.
