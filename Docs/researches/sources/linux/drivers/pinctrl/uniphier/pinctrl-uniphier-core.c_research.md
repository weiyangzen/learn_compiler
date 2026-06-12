# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-core.c

## Purpose

This file is the shared UniPhier pinctrl implementation used by the SoC-specific UniPhier pinctrl drivers. It adapts `struct uniphier_pinctrl_socdata` tables into Linux pinctrl, pinmux, pinconf, GPIO mux, and system sleep restore operations. The SoC files provide pins, groups, functions, GPIO mux value policy, and capability flags; this core file performs the register programming through a syscon `regmap`.

## Important APIs/data structures

- `struct uniphier_pinctrl_priv` stores the registered `pinctrl_desc`, `pinctrl_dev`, syscon `regmap`, selected SoC data, and suspend/resume register-region list.
- `struct uniphier_pinctrl_reg_region` records register bases, register counts, and saved values for PM sleep restore.
- `uniphier_pctlops` exposes group count, group names, group pins, generic DT mapping, and optional debugfs pin state display.
- `uniphier_confops` supports generic pin config get/set for bias, drive strength, input enable, and group config application.
- `uniphier_pmxops` exposes functions, function groups, function selection, GPIO request muxing, and sets `.strict = true`.
- `uniphier_pinctrl_probe()` is the exported common probe used by every SoC driver.
- `uniphier_pinctrl_pm_ops` is exported for SoC platform drivers.

## Control flow

Probe validates mandatory SoC data, allocates private state, resolves the parent device tree node into a syscon regmap, fills `pinctrl_desc`, initializes PM save regions, registers the pinctrl device, and stores private state with the platform device.

Group and function callbacks are direct table lookups into `socdata->groups` and `socdata->functions`. Pin configuration calls dispatch by generic `enum pin_config_param`: bias operations validate the pin's encoded pull direction and update `UNIPHIER_PINCTRL_PUPDCTRL_BASE`; drive-strength operations map encoded drive type to 1-bit, 2-bit, 3-bit, or fixed-strength tables and update the appropriate drive-control base; input-enable operations update `UNIPHIER_PINCTRL_IECTRL_BASE` unless the pin is always input-enabled.

Mux selection applies each group's `muxvals` to the corresponding pins. `uniphier_pmx_set_one_mux()` first enables input where required, skips dedicated pins with negative mux values, then writes mux fields under `UNIPHIER_PINCTRL_PINMUX_BASE`. The register layout changes when `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE` is set, in which case a write to `UNIPHIER_PINCTRL_LOAD_PINMUX` latches the mux settings.

GPIO requests translate the requested pin into a GPIO offset using the `pinctrl_gpio_range`, call the SoC's `get_gpio_muxval()` callback, and reuse the same one-pin mux writer.

For PM sleep, the driver scans the SoC pin metadata to determine how many pinmux, drive, pull, and input-enable registers need preservation, allocates those regions, bulk-reads them on suspend, bulk-writes them on resume, and reloads pinmux when debug mux is separate.

## Dependencies

The file depends on Linux pinctrl core APIs, generic pinconf helpers, pinctrl utility DT mapping/freeing helpers, platform driver APIs, device tree parent lookup, syscon-to-regmap lookup, `regmap_read()`, `regmap_update_bits()`, `regmap_bulk_read()`, and `regmap_bulk_write()`. It also depends on UniPhier-specific metadata helpers and definitions from `pinctrl-uniphier.h`.

## Integration points

Each SoC-specific driver calls `uniphier_pinctrl_probe(pdev, &..._pindata)` and references `&uniphier_pinctrl_pm_ops` from its platform driver. Device tree integration requires the pinctrl node to have a parent syscon node because probe obtains the regmap from the parent. GPIO integration is through `gpio_request_enable` and the SoC-specific `get_gpio_muxval` callback. Device tree pin states enter through `pinconf_generic_dt_node_to_map_all`.

## Risks

The core assumes SoC tables are internally consistent: group pin counts must match mux value counts, encoded drive/pull/input metadata must point at valid register fields, and GPIO ranges must map offsets expected by the SoC callback. Negative mux values intentionally mean dedicated pins, so confusing them with invalid data would silently skip mux writes. Input-enable sharing prevents per-pin disabling unless `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL` is set. The debug-mux capability changes mux register packing and requires the load register; wrong caps would program incorrect fields. Fixed-strength pins use a zero mask path, so unsupported strengths are rejected by table comparison rather than register writes.

## Test/build signals

Useful build signal is successful compilation of UniPhier pinctrl drivers with the common header and all referenced exported symbols. Runtime signals include successful platform probe, absence of `failed to get regmap` or `failed to register UniPhier pinctrl driver`, valid debugfs pin reports when enabled, successful application of DT pin states, GPIO requests selecting expected mux values, and suspend/resume preserving pinmux, drive, pull, and input-enable state.
