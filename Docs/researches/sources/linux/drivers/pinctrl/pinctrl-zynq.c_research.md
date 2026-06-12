# Research: sources/linux/drivers/pinctrl/pinctrl-zynq.c

## Purpose
This driver implements pinctrl, pinmux, and pinconf support for Xilinx Zynq MIO pins. It provides static MIO pin descriptions, peripheral groups, mux function definitions, syscon-backed register programming, and generic pin configuration parsing including a custom `io-standard` property.

## Important APIs and Data Structures
Core data structures are `struct zynq_pinctrl`, `struct zynq_pctrl_group`, and `struct zynq_pinmux_function`. Important callbacks include `zynq_pctrl_get_*()`, `zynq_pmux_get_*()`, `zynq_pinmux_set_mux()`, `zynq_pinconf_cfg_get()`, `zynq_pinconf_cfg_set()`, `zynq_pinconf_group_set()`, and `zynq_pinctrl_probe()`. The descriptor `zynq_desc` binds pinctrl, pinmux, and pinconf ops.

## Control Flow
Probe allocates driver state, looks up a syscon regmap from the `syscon` phandle, uses the memory resource start as the pinctrl register offset, attaches static groups/functions, and registers the pinctrl device. During mux selection, SD card write-protect and card-detect functions use dedicated mux registers; other functions iterate over the selected group's pins and program each pin's mux bits. Pinconf get/set reads a pin register, interprets bias, tristate, slew, low-power receiver disable, and IO standard bits, then writes the modified register back.

## Dependencies
The driver depends on a syscon regmap, OF platform matching with `xlnx,pinctrl-zynq`, generic DT pinconf parsing, `pinctrl-utils.c` for map cleanup, and Linux pinctrl/pinmux/pinconf core APIs.

## Integration Points
Device Tree pinctrl states are parsed by `pinconf_generic_dt_node_to_map_all()`. Peripheral drivers select groups/functions through normal pinctrl state lookup. The custom `io-standard` parameter is exposed through pinconf generic custom parameter plumbing and debugfs config dumping when enabled.

## Risks
The static group/function tables must match Zynq MIO hardware constraints. SDIO CD/WP paths are special and use function-specific register offsets, masks, and shifts, so they are higher-risk than ordinary per-pin mux writes. `PIN_CONFIG_POWER_SOURCE` and custom `PIN_CONFIG_IOSTANDARD` share the IO standard bits, which callers must understand. Pins beyond `ZYNQ_NUM_MIOS` are rejected for pinconf.

## Test and Build Signals
Build signals include successful linkage with syscon/regmap and generic pinconf helpers. Runtime validation includes probe logging, successful DT state selection for common peripherals, correct SDIO CD/WP routing, and pinconf readback matching expected pull, tristate, slew, low-power, and IO standard settings.
