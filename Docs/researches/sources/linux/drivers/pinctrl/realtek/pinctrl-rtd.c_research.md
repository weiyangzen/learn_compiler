# Research: sources/linux/drivers/pinctrl/realtek/pinctrl-rtd.c

## Purpose
This file implements the shared Realtek DHC pinctrl core. It consumes SoC-specific descriptor tables, registers pinctrl/pinmux/pinconf operations, programs mux and electrical configuration registers through MMIO regmap, and optionally saves/restores configured register ranges across system sleep.

## Important APIs/Data Structures
- `struct rtd_pinctrl` stores device state, pinctrl device, mapped MMIO base, runtime `pinctrl_desc`, SoC descriptor pointer, MMIO regmap, and optional saved register arrays.
- `rtd_custom_bindings[]` defines Realtek custom pinconf properties: `realtek,drive-strength-p`, `realtek,drive-strength-n`, `realtek,duty-cycle`, and `realtek,high-vil-microvolt`.
- `rtd_pinctrl_ops` exposes groups, group pins, DT mapping, and debug display from the SoC descriptor.
- `rtd_pinmux_ops` exposes functions and programs mux bits via `rtd_pinctrl_set_one_mux()`.
- `rtd_pinconf_ops` applies generic and custom pin configuration through `rtd_pconf_parse_conf()`.
- `rtd_pinctrl_probe()` is exported for SoC-specific platform drivers; `realtek_pinctrl_pm_ops` is exported for shared suspend/resume handling.

## Control Flow
- SoC drivers call `rtd_pinctrl_probe(pdev, desc)` with an `rtd_pinctrl_desc` table.
- Probe maps MMIO resource 0, initializes a 32-bit relaxed MMIO regmap, fills a runtime `pinctrl_desc`, registers pinctrl, stores driver data, and allocates PM save buffers if `pin_range` is provided.
- Pinctrl group/function callbacks read from `data->info` arrays supplied by the SoC file.
- Mux selection finds each pin's `rtd_pin_desc`, searches for the requested function name, and updates `mux_mask` bits at `mux_offset`.
- Pinconf group setting expands a group to pins, and per-pin setting calls `rtd_pconf_parse_conf()` for each packed config.
- Suspend iterates configured register ranges and stores every 32-bit register; resume writes them back in the same order.

## Dependencies
- Uses Linux MMIO, platform-device, OF address, regmap-mmio, pinctrl, pinmux, pinconf-generic, seq_file, and module APIs.
- Includes shared pinctrl internals `../core.h`, utilities `../pinctrl-utils.h`, and Realtek descriptors from `pinctrl-rtd.h`.
- Expects SoC descriptor arrays for pins, groups, functions, muxes, configs, optional special configs, and optional PM register ranges.

## Integration Points
- SoC-specific Realtek drivers link against exported `rtd_pinctrl_probe()` and pass their `struct rtd_pinctrl_desc`.
- Device tree pinctrl maps are parsed by `pinconf_generic_dt_node_to_map_all`.
- GPIO requests switch the requested pin to a mux function named `gpio`.
- Shared PM integration is through exported `realtek_pinctrl_pm_ops`.

## Risks
- The checked source contains duplicated `val = set_val << sconfig_desc->dcycle_offset;` in the duty-cycle path.
- In `PIN_CONFIG_SLEW_RATE`, `set_val` is computed from arguments 1/10/20/30 but `val = arg << sr_off` writes the raw argument rather than `set_val`, which looks inconsistent with the mask width.
- In the `RTD_DUTY_CYCLE` case, `reg_off = config_desc->reg_offset` is used even though the mask/value offsets come from `sconfig_desc`; this may be wrong when special config registers differ.
- `rtd_pin_config_get()` returns `-ENOTSUPP` for all parameters, so readback is not implemented even though set paths exist.
- Descriptor arrays are indexed directly by pin number in `rtd_pinctrl_find_mux()` and `rtd_pinctrl_find_config()`; sparse or mismatched SoC arrays can read invalid entries.
- Custom symbol names use `STRENGH` spelling, which is ABI-internal but easy to propagate incorrectly.

## Test/Build Signals
- Build signal: `CONFIG_PINCTRL_RTD` should compile this file with `PINMUX`, `GENERIC_PINCONF`, and `REGMAP_MMIO` selected.
- Probe signal: a SoC driver calling `rtd_pinctrl_probe()` should map MMIO, initialize regmap, and register pinctrl successfully.
- Functional signal: selecting a mux function should update only the described mux mask and pinconf should update only the requested electrical bits.
- PM signal: if `pin_range` is provided, suspend should read all configured ranges and resume should write them back without regmap errors.
- Failure signals include failed MMIO mapping, failed regmap init, failed pinctrl registration, unsupported pin config fields, invalid drive/slew arguments, and missing function names in a pin's mux list.
