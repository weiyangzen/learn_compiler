# Research: sources/linux/drivers/pinctrl/pinctrl-k210.c

## Purpose

This file implements the Kendryte/Canaan K210 FPIOA pin controller. The K210 FPIOA can route many internal peripheral functions to any of 48 external IO pins, and this driver exposes that routing through Linux pinmux while exposing electrical settings through generic pinconf.

The driver is built in with `builtin_platform_driver()` under the name `k210-fpioa` and binds to `canaan,k210-fpioa`. It also models eight IO power-domain groups as pinctrl groups with no pins, allowing power-source selection through group pinconf.

## Important APIs and Data Structures

- `struct k210_fpioa` describes the memory-mapped FPIOA register block: 48 pin configuration registers plus function tie-enable and tie-value arrays.
- `struct k210_fpioa_data` stores device state, the pinctrl device, the mapped FPIOA registers, a syscon regmap for IO power selection, and the power register offset.
- `k210_pins[]` declares 48 pins named `IO_0` through `IO_47`.
- `k210_group_names[]` declares one group per IO pin plus eight power-domain groups named `A0`, `A1`, `A2`, `B3`, `B4`, `B5`, `C6`, and `C7`.
- `enum k210_pinctrl_mode_id` and `k210_pinconf_mode_id_to_mode[]` map each function class to default electrical mode bits.
- `struct k210_pcf_info` records a function name and its default mode class. `k210_pcf_infos[]` is indexed by the `K210_PCF_*` values from `dt-bindings/pinctrl/k210-fpioa.h`.
- Pinconf custom parameters `output-polarity-invert` and `input-polarity-invert` map to local config IDs after `PIN_CONFIG_END`.
- `k210_pinconf_drive_strength[]` maps hardware drive selectors to maximum current in microamps.
- Operation tables are `k210_pinctrl_ops`, `k210_pinmux_ops`, and `k210_pinconf_ops`.

## Control Flow

Probe starts in `k210_fpioa_probe()`. It allocates driver state, maps the FPIOA MMIO resource, enables the required `ref` clock and optional `pclk`, resolves the `canaan,k210-sysctl-power` syscon phandle with one argument for the power register offset, initializes tied input functions, and registers the pinctrl descriptor.

Function tie initialization in `k210_fpioa_init_ties()` scans the function table in 32-function chunks. Functions whose default mode is `K210_PC_DEFAULT_IN_TIE` have their corresponding tie value and tie enable bits set before pinctrl registration, providing a fixed input value for internal functions that need one when not externally driven.

Pinmux is intentionally broad: `k210_pinmux_get_function_groups()` reports that every function can be mapped to any of the 48 pin groups. `k210_pinmux_set_mux()` rejects group selectors beyond the 48 real pins, then calls `k210_pinmux_set_pin_function()`, which combines the function ID with that function's default mode bits and writes the selected pin register.

Pin configuration enters through `k210_pinconf_set()` and `k210_pinconf_set_param()`. The setter reads the current pin register, modifies fields for bias, drive strength, input enable, Schmitt trigger, output level, output enable, slew rate, or polarity inversion, then writes the updated register. `PIN_CONFIG_LEVEL` first selects the `CONSTANT` function, enables output mode, and uses output inversion to represent a low level.

Group configuration is only meaningful for the eight power-domain groups. `k210_pinconf_group_set()` rejects selectors below `K210_NPINS`; for power groups it accepts only `PIN_CONFIG_POWER_SOURCE` and updates the sysctl power register bit corresponding to the group index.

Device-tree parsing is customized in `k210_pinctrl_dt_node_to_map()` and `k210_pinctrl_dt_subnode_to_map()`. A node with a `groups` string property is treated as a generic group config node. Otherwise, `pinmux` u32 cells are decoded using `K210_PG_PIN` and `K210_PG_FUNC`; for each entry the driver emits a mux map and, if present, a per-pin config map using generic pinconf parsing.

## Dependencies

This driver depends on Linux pinctrl, pinmux, pinconf-generic, pinctrl utility helpers, MMIO accessors, platform devices, clocks, OF parsing, regmap, syscon lookup, and seq_file debug output.

It depends on `dt-bindings/pinctrl/k210-fpioa.h` for the function IDs used to index `k210_pcf_infos[]`. It also requires a syscon provider referenced by `canaan,k210-sysctl-power` and clock providers for `ref` and optionally `pclk`.

## Integration Points

- Device tree compatible: `canaan,k210-fpioa`.
- The controller resource must map the FPIOA register block.
- DT pinmux cells are encoded with a function ID, output value bit, and pin field; this driver uses the pin and function fields for mux map generation.
- Power-domain groups use the syscon phandle `canaan,k210-sysctl-power` and are configured with `PIN_CONFIG_POWER_SOURCE`.
- Pinconf consumers use standard generic parameters such as bias, drive strength, input enable, output enable, Schmitt trigger, slew rate, and level, plus the two custom polarity properties registered in the pinctrl descriptor.

## Risks

- `K210_PC_BIAS_MASK` is defined as `(K210_PC_PU & K210_PC_PD)`, which evaluates to zero because the pull-up and pull-down bits do not overlap. As written, `PIN_CONFIG_BIAS_DISABLE` does not clear either bias bit.
- `k210_pinctrl_dt_subnode_to_map()` validates decoded pin numbers but does not explicitly bounds-check decoded function IDs before indexing `k210_pcf_infos[]`.
- The pinconf getter table is absent; debug output can show raw registers, but standard pinconf get requests are not implemented.
- Power-domain groups are represented as groups with no pins. This is intentional but means selector handling must keep real pin groups and power groups distinct.
- `PIN_CONFIG_LEVEL` changes the mux function to `CONSTANT`, so applying a level config can overwrite a previously selected peripheral function.
- Drive strength conversion selects the highest hardware level whose maximum current is less than or equal to the requested value; requests below the minimum supported value fail.

## Test and Build Signals

- The file should compile with the K210 FPIOA binding header available and with pinctrl utility helpers enabled.
- Probe testing requires a valid MMIO resource, enabled `ref` clock, optional `pclk` behavior, and a resolvable `canaan,k210-sysctl-power` syscon phandle with one argument.
- DT tests should cover both parsing paths: generic `groups` config nodes for power domains and `pinmux` u32 entries for pin/function routing.
- Pinmux tests should verify that any valid function can be assigned to any of the 48 IO pins and that power-domain group selectors are rejected by mux operations.
- Pinconf tests should cover drive strength in both mA and uA forms, custom input/output inversion properties, output level side effects, and group-only `PIN_CONFIG_POWER_SOURCE`.
- Runtime debug signals include raw pin register dumps from `pin_config_dbg_show` and voltage readback text for power groups in `pin_config_group_dbg_show`.
