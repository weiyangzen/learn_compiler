# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson.c

## Purpose

This file is the shared Amlogic Meson pinctrl and GPIO core. It turns SoC-specific `meson_pinctrl_data` tables into a registered pinctrl device, generic pinconf provider, and gpiolib chip backed by MMIO regmaps.

## Important APIs/Data Structures

- `meson_pinctrl_probe()` is the common probe entry used by Meson SoC-specific platform drivers.
- `meson_get_bank()` and `meson_calc_reg_and_bit()` translate a logical pin and register type into a bank-local register offset and bit.
- `meson_pctrl_ops` exposes group enumeration and generic DT pinconf map parsing.
- Exported pinmux helpers `meson_pmx_get_funcs_count()`, `meson_pmx_get_func_name()`, and `meson_pmx_get_groups()` let generation-specific pinmux implementations reuse function tables.
- `meson_pinconf_ops` implements bias, drive-strength, output-enable, and output-level configuration.
- `meson_gpiolib_register()` configures `struct gpio_chip` callbacks for GPIO direction, get, and set.
- `meson_map_resource()` maps named DT register ranges into regmaps.

## Control Flow

- `meson_pinctrl_probe()` allocates `struct meson_pinctrl`, obtains match data, parses DT resources, fills a `pinctrl_desc`, registers pinctrl, then registers the GPIO chip.
- `meson_pinctrl_parse_dt()` expects exactly one GPIO child node, maps `mux` and `gpio` register ranges, optionally maps `pull`, `pull-enable`, and `ds`, then runs a SoC-specific parse hook if present.
- Pinconf set requests dispatch by `PIN_CONFIG_*` parameter: bias changes update pull and pull-enable maps, output changes update GPIO direction/output bits, and drive strength updates two-bit drive fields.
- Pinconf get requests read the same register fields and repack the requested generic pin configuration.
- GPIO callbacks are thin wrappers around pinconf helpers, with Meson direction polarity normalized for gpiolib.

## Dependencies

- Linux pinctrl, pinmux, pinconf-generic, gpiolib, regmap, OF address, and platform-device APIs.
- Internal pinctrl utilities from `../core.h` and `../pinctrl-utils.h`.
- SoC-specific data supplied through `struct meson_pinctrl_data` in companion files.

## Integration Points

- SoC files integrate by providing `pins`, `groups`, `funcs`, `banks`, `pmx_ops`, optional `pmx_data`, and optional `parse_dt`.
- First-generation and AXG-generation pinmux implementations integrate through `pc->data->pmx_ops`.
- Board device trees integrate through named register resources and generic pin configuration properties.
- gpiolib users interact through the registered `gpio_chip`, while pinctrl consumers select function/group states through the pinctrl core.

## Risks

- `meson_regmap_config` is a shared static object updated before each regmap creation; concurrent probe assumptions should be treated carefully.
- `meson_pinconf_group_set()` ignores per-pin errors while iterating group pins, so one failed pin configuration may not be reported.
- Drive-strength handling clamps unsupported values to 4 mA after warning, which may hide a board-level mismatch.
- Incorrect bank descriptors in SoC files make the common register calculation write unrelated bits.
- The DT parser rejects missing or multiple GPIO child nodes, so binding shape must match the driver's expectations.

## Test/Build Signals

- Build signal: this object must export the common Meson symbols consumed by SoC and pinmux objects.
- Probe signal: successful logs require `mux` and `gpio` resources, with optional pull and drive-strength resources depending on SoC hook.
- Runtime signal: `gpioinfo`, pinctrl debugfs, and consumer driver pin state selection should show registered groups/functions and working GPIO direction/value changes.
- Failure signal: errors such as `mux registers not found`, `gpio registers not found`, or `multiple gpio nodes` identify DT/resource integration problems.
