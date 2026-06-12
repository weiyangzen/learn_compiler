# Research: sources/linux/drivers/pinctrl/pinctrl-k230.c

## Purpose

This file implements the Canaan K230 pin controller as a loadable platform driver. It exposes 64 IO pins, parses the available functions and groups from the controller's device-tree children, programs mux select bits in per-pin registers, and applies generic pin configuration settings such as drive strength, bias, input/output enable, power source, slew rate, and Schmitt trigger.

The driver binds to `canaan,k230-pinctrl` and registers a pinctrl descriptor named `k230-pinctrl`.

## Important APIs and Data Structures

- `K230_NPINS` fixes the controller at 64 pins, declared in `k230_pins[]` as `IO0` through `IO63`.
- Register bit definitions describe one 32-bit register per pin. Important fields include `K230_PC_DS`, `K230_PC_BIAS`, `K230_PC_OE`, `K230_PC_IE`, `K230_PC_MSC`, `K230_PC_SL`, `K230_PC_ST`, and `K230_PC_SEL`.
- `struct k230_pin_conf` stores a mux function selector plus parsed pinconf array for one pin entry in a group.
- `struct k230_pin_group` stores a group name, its pin list, pin count, and per-pin configuration data.
- `struct k230_pmx_func` stores a function name, its group names, corresponding group indexes, and group count.
- `struct k230_pinctrl` is the main driver state: device, embedded `pinctrl_desc`, registered pinctrl device, MMIO regmap, base pointer, dynamically parsed groups, and dynamically parsed functions.
- `k230_regmap_config` configures a 32-bit MMIO regmap with 4-byte stride and max register `0x100`.
- Operation tables are `k230_pctrl_ops`, `k230_pmxops`, and `k230_pinconf_ops`.

## Control Flow

Probe starts in `k230_pinctrl_probe()`. The driver allocates `struct k230_pinctrl`, fills an embedded `pinctrl_desc`, maps the MMIO resource, creates a regmap over the pin registers, parses the device tree into dynamic function/group tables, and registers with the pinctrl core through `devm_pinctrl_register()`.

Device-tree parsing is two-pass. `k230_pinctrl_child_count()` first counts top-level child nodes as functions and their child nodes as groups. `k230_pinctrl_parse_dt()` allocates arrays sized from those counts, then calls `k230_pinctrl_parse_functions()` for each function node. Each function records its child group names and indexes, and each group is parsed by `k230_pinctrl_parse_groups()`.

Group parsing reads the group's `pinmux` property as big-endian u32 cells. Each cell is split into `pin = mux_data >> 8` and `func = mux_data & 0xff`. The group stores the pin number, the mux selector to later program into `K230_PC_SEL`, and a parsed generic pinconf array copied from the same group node for each pin entry.

DT map generation in `k230_dt_node_to_map()` expects the requested state node name to match a parsed function name. For every group belonging to that function, it emits one `PIN_MAP_TYPE_MUX_GROUP` map plus one `PIN_MAP_TYPE_CONFIGS_PIN` map for each pin in the group, pointing at the per-pin config arrays captured during DT parsing.

Pinmux setting enters through `k230_set_mux()`. For each pin in the selected group it updates that pin's register at `pin * 4`, writing the group's per-pin mux selector into `K230_PC_SEL`. It also stores the active group pointer in `k230_pins[pins[cnt]].drv_data` so debug display can show the group name.

Pin configuration uses `k230_pinconf_set()` and `k230_pinconf_set_param()`. The setter validates the pin number, iterates each generic config, reads the current pin register, modifies the corresponding bit or field, and writes the register back. `k230_pinconf_get()` performs the reverse extraction and repacks the requested parameter and argument.

## Dependencies

This driver depends on Linux module support, platform device probing, OF parsing, MMIO mapping, regmap, pinctrl core, pinmux, generic pinconf, and seq_file debug output.

It includes local pinctrl internals through `core.h` and `pinconf.h`. Unlike the K210 and Ingenic drivers, it does not use static function/group tables for the SoC; the function and group model is supplied by device tree.

## Integration Points

- Device tree compatible: `canaan,k230-pinctrl`.
- The controller node must provide an MMIO resource covering the pin register block.
- Top-level child nodes are interpreted as function names; child nodes beneath each function are interpreted as groups.
- Each group node must provide a `pinmux` property where each u32 encodes the pin number in the high bits and the mux selector in the low byte.
- Generic pinconf properties on group nodes are parsed and later emitted as per-pin config maps.
- Pinctrl consumers select states whose node names must match parsed function names, because `k230_dt_node_to_map()` resolves the requested function with `k230_name_to_funtion(info, np_config->name)`.

## Risks

- `k230_name_to_funtion()` contains a spelling error in the function name, but it is internally consistent and only cosmetic.
- `k230_pinctrl_parse_functions()` uses static local variables `idx` and `i`. Because they persist across calls and probes, this is fragile for reprobe, multiple controllers, or any future error-retry path.
- Group parsing does not validate that decoded pin numbers are below `K230_NPINS`; invalid DT data can later index `k230_pins[]` or access registers out of range.
- The parsed config arrays are allocated by `pinconf_generic_parse_dt_config()` and stored in devm-owned group data, but they are not visibly freed by this driver; ownership expectations depend on generic pinconf allocation semantics.
- `k230_pinconf_set_param()` rejects disabling output enable and input enable by returning `-EINVAL` when `arg` is zero, so those generic parameters are effectively enable-only.
- Pull-up and pull-down setters set their bit without clearing the opposite bias bit first; malformed or repeated configs can leave both bits set until `PIN_CONFIG_BIAS_DISABLE` clears the whole bias field.
- `k230_dt_free_map()` only frees the map array, not config arrays, because maps point back to stored group config arrays. This is correct for its current ownership model but would break if config storage became per-map.

## Test and Build Signals

- The file should compile as a module-capable platform driver and exports an OF module table for `canaan,k230-pinctrl`.
- Probe tests require a valid MMIO resource and a DT hierarchy with at least the expected function/group structure and `pinmux` properties.
- DT validation should cover missing `pinmux`, invalid pin numbers, multiple functions, groups with multiple pins, and state node names that do not match any parsed function.
- Pinmux tests should confirm that `K230_PC_SEL` is updated per pin and that debug output reflects the active group through `drv_data`.
- Pinconf tests should exercise get/set paths for Schmitt trigger, drive strength, bias disable, pull up/down, output/input enable, power source, and slew rate, including rejection of unsupported parameters.
- Runtime debug signals include formatted pin status from `k230_pinctrl_pin_dbg_show()` and raw register dumps from `k230_pconf_dbg_show()`.
