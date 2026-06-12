# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-mvebu.c

## Purpose

This file is the shared Marvell MVEBU pinctrl core. It converts SoC-specific `mvebu_pinctrl_soc_info` tables into Linux pinctrl groups, functions, pinconf operations, pinmux operations, GPIO request handling, DT map parsing, and simple MMIO/regmap probe helpers.

## Important APIs/data structures

- Internal `struct mvebu_pinctrl` stores the registered pinctrl device, descriptor, groups, functions, and active variant.
- Internal `struct mvebu_pinctrl_group` binds a control, control data, pins, settings, and generated group name.
- Internal `struct mvebu_pinctrl_function` maps one function name to all groups supporting it.
- Exported register helpers `mvebu_mmio_mpp_ctrl_get/set()` and `mvebu_regmap_mpp_ctrl_get/set()` read or update four-bit mux fields.
- `mvebu_pinctrl_probe()` is the main registration path.
- `mvebu_pinctrl_simple_mmio_probe()` and `mvebu_pinctrl_simple_regmap_probe()` populate `control_data` for common single-base controllers.

## Control flow

`mvebu_pinctrl_probe()` validates platform data, allocates the private state, initializes pinctrl, pinmux, and pinconf ops, and counts pins/groups from the SoC controls. Named controls become one group; unnamed controls are expanded into one group per pin with generated names like `mpp12`. It assigns each `mvebu_mpp_mode` to the group containing its pin id, counts settings, flags GPIO/GPI/GPO settings, and skips settings unsupported by the active variant. It then builds unique functions and their group lists, registers the pinctrl device, and adds GPIO ranges.

Normal pinmux calls find the setting whose name matches the selected function, write its `.val` through the group's control callback, and report errors for unsupported function/group pairs. GPIO requests either call a SoC-specific GPIO request callback or select the first GPIO/GPI/GPO setting. DT parsing consumes `marvell,function` and `marvell,pins` and emits mux maps.

## Dependencies

The core depends on platform devices, OF properties, syscon/regmap, MMIO, GPIO ranges, pinctrl/pinmux/pinconf framework headers, seq_file, and devm allocation APIs. It depends on `pinctrl-mvebu.h` for public structures and macros.

## Integration points

Every MVEBU SoC file in this subset feeds this core through `pdev->dev.platform_data`. DT integration is through the core's `marvell,function` and `marvell,pins` parser. GPIO integration is through `pinctrl_add_gpio_range()` and pinmux `.gpio_request_enable`/`.gpio_set_direction`.

## Risks

`mvebu_pinctrl_dt_node_to_map()` allocates `nmaps` entries but sets `*num_maps = nmaps` even when unknown pins or unsupported functions were skipped, which can leave unused map slots. Function/group error messages index `func->groups[gid]`, but `gid` is a global group selector, not an index into that function's groups. SoC tables must provide modes matching control ranges; unknown modes only warn and are ignored. Static SoC info reused by drivers can make `control_data` lifetime and multi-instance behavior fragile.

## Test/build signals

Build signals include all SoC drivers compiling against the exported helpers. Runtime signals include generated group names for unnamed controls, correct variant filtering, correct `debugfs` current/available reporting, successful DT map creation, mux writes via MMIO or regmap helpers, GPIO request acceptance only for supported GPIO/GPI/GPO modes, and successful registration messages plus GPIO range additions.
