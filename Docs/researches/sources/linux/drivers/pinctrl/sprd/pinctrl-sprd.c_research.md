# Research: sources/linux/drivers/pinctrl/sprd/pinctrl-sprd.c

## Purpose
This is the common Spreadtrum pinctrl core. It turns an SoC pin table from a wrapper driver into Linux pinctrl groups, pinmux functions, pin configuration operations, and shutdown handling.

## Important APIs/Data Structures
`struct sprd_pin` is the internal expanded pin descriptor: name, pin number, type, register address, and global-control bit metadata. `struct sprd_pin_group` stores DT-derived group names and pin arrays. `struct sprd_pinctrl_soc_info` holds all groups, pins, and group names. `struct sprd_pinctrl` is per-device state with `dev`, `pctl`, `base`, and `info`.

The exported APIs are `sprd_pinctrl_core_probe()`, `sprd_pinctrl_remove()`, and `sprd_pinctrl_shutdown()`. Custom pinconf parameters are `sprd,control` and `sprd,sleep-mode`, mapped to `SPRD_PIN_CONFIG_CONTROL` and `SPRD_PIN_CONFIG_SLEEP_MODE`.

## Control Flow
`sprd_pinctrl_core_probe()` allocates driver state, ioremaps the controller, stores platform data, expands the SoC `struct sprd_pins_info` array with `sprd_pinctrl_add_pins()`, parses DT groups with `sprd_pinctrl_parse_dt()`, builds `pinctrl_pin_desc` entries, and registers a pinctrl device.

DT parsing counts child and grandchild group nodes. Each group reads a `pins` string list and resolves names with `sprd_pinctrl_get_id_by_name()`. `sprd_dt_node_to_map()` later maps a selected DT node into optional mux and config maps. A one-pin group becomes a pin config map; multi-pin groups become group config maps.

Pinmux exposes four generic functions named `func1` through `func4`. `sprd_pmx_set_mux()` applies function bits 4 and 5 only to `COMMON_PIN` registers in the selected group.

Pinconf reads and writes either global-control bitfields or common/misc pin registers. Common pin settings cover sleep mode, sleep input/output, high impedance, drive strength, pull up/down, Schmitt input, and bias disable. Group setters simply apply the same pinconf list to each pin.

`sprd_pinctrl_shutdown()` optionally selects a pinctrl state named `shutdown`.

## Dependencies
The implementation depends on core pinctrl, pinmux, pinconf generic parsing, pinctrl utilities, OF child-node traversal, devm memory/resource helpers, and MMIO accessors. SoC wrappers provide `struct sprd_pins_info` arrays encoded by `pinctrl-sprd.h`.

## Integration Points
SoC-specific files call `sprd_pinctrl_core_probe()`. Board DT nodes provide child groups with `pins`, optional `function`, and generic/custom pinconf properties. The registered `pinctrl_ops`, `pinmux_ops`, and `pinconf_ops` integrate with the Linux pinctrl state selection path.

## Risks
Register address computation assumes the SoC array is ordered by global, common, then misc pins. `sprd_pctrl_group_name()` does not bounds-check selectors. `sprd_pmx_set_mux()` computes `grp` before validating `group_selector`, so a bad selector can dereference out of range. Drive-strength accepts 2 to 60 mA but the encoder only maps specific values; unsupported in-range values silently become 2 mA encoding. Pull-up only recognizes 20000 and 4700 ohms, with other arguments clearing the pull-up bits.

## Test/Build Signals
Compile-test should catch API mismatches with pinctrl and OF helpers. Runtime probe should show valid pin debug output and no DT parse failures. Functional tests should cover DT groups with one and multiple pins, all four mux functions, custom `sprd,control` and `sprd,sleep-mode`, sleep versus active bias behavior, and shutdown-state selection.
