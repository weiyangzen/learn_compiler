# Research: sources/linux/drivers/pinctrl/pinctrl-generic.c

## Purpose
This file provides a generic helper for pin controller drivers that define pins, functions, groups, and pin configuration from device tree rather than hard-coding all groups and functions in the driver. Its exported entry point, `pinctrl_generic_pins_function_dt_node_to_map()`, parses a DT node containing `pins` and `function` properties, creates generic pinctrl groups/functions, and builds pinctrl maps for mux and optional pin configuration.

## Important APIs and Data Structures
The main exported API is `pinctrl_generic_pins_function_dt_node_to_map()`. Its private worker, `pinctrl_generic_pins_function_dt_subnode_to_map()`, parses one pin group node.

Important data passed through the flow includes `struct pinctrl_dev`, `struct device_node`, dynamically built `struct pinctrl_map` arrays, per-group pin arrays, per-group function-name arrays, generic pinconf config arrays, and the `group_names` array later passed to `pinmux_generic_add_function()`.

The helper uses `pinctrl_utils_reserve_map()`, `pinctrl_utils_add_map_mux()`, `pinctrl_utils_add_map_configs()`, `pinctrl_generic_add_group()`, `pinmux_generic_add_function()`, and `pinconf_generic_parse_dt_config()`.

## Control Flow
`pinctrl_generic_pins_function_dt_node_to_map()` initializes `*maps` and `*num_maps`, then checks whether the supplied DT node itself has a `pins` property. If it does, the node is treated as a single pins/function node. The helper allocates one group name slot, parses that node through the subnode worker, and adds one function named after the node.

If the top-level node does not contain `pins`, it is treated as a parent of multiple child groups. The helper counts available children, allocates a group-name array of that size, parses each child with `pinctrl_generic_pins_function_dt_subnode_to_map()`, then adds one function named after the parent node with all parsed group names.

The subnode worker validates that the node has at least one `pins` element, creates a group name from `parent.child`, allocates `pins` and `functions` arrays, reads every pin number from the `pins` property, reads the `function` string, reserves and adds a mux map, registers the group with `pinctrl_generic_add_group()`, parses generic pin configuration, and adds a config map when configs are present. On errors in the public helper, allocated maps are freed through `pinctrl_utils_free_map()`.

## Dependencies
This helper depends on OF property parsing, devm memory allocation, the pinctrl core, generic pinctrl group support, generic pinmux function support, generic pinconf parsing, and pinctrl map utility helpers. It is exported with `EXPORT_SYMBOL_GPL`, so GPL-compatible pinctrl drivers can use it.

## Integration Points
Drivers use this function as their `dt_node_to_map` callback when hardware supports DT-described pin groups. It integrates DT mux maps with runtime-created groups and functions instead of requiring static tables. The group name format is derived from DT node names, and the function name is derived from the parent or direct node name.

The helper also bridges mux and pinconf handling: it always creates a mux map for a parsed group and conditionally adds a group config map when generic pinconf properties are present.

## Risks
The parser requires at least one integer in `pins` and a readable `function` string. Missing or malformed properties fail mapping. The function string is read once per pin into the `functions` array, so the current model assumes one function property applies to every pin in the group.

Group and function names are generated from DT node names, so duplicate node names under different contexts or unstable naming can affect lookup behavior. The helper creates runtime groups and functions through generic registries; repeated parsing of equivalent nodes must be compatible with those registries' duplicate-handling behavior.

The direct-node path passes the same node as parent and child, producing a `node.node` style group name. That is intentional in this implementation but is a naming detail consumers may notice in debug output.

## Test and Build Signals
Build coverage should include generic pinctrl groups, generic pinmux functions, generic pinconf, OF, and pinctrl utility support. Unit-style validation should cover a direct node with `pins`, a parent with multiple available children, nodes with and without pin configuration properties, invalid empty `pins`, missing `function`, and error cleanup after a partial map allocation.

Runtime signals are successful registration of generated groups through `pinctrl_generic_add_group()`, generated functions through `pinmux_generic_add_function()`, one mux map per parsed group, and one config map only when generic pinconf properties are present.
