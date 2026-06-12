# Research: sources/linux/drivers/pinctrl/actions/pinctrl-owl.h

## Purpose

`pinctrl-owl.h` defines the shared data contract between the Actions OWL common pinctrl driver and the SoC-specific S500/S700/S900 pin description files. It provides macros for declaring mux, drive, slew, pull, Schmitt trigger, function, pad-info, and GPIO-port tables, plus the data structures consumed by `pinctrl-owl.c`.

## Important APIs and data structures

- `MUX_PG`, `DRV_PG`, and `SR_PG` build `struct owl_pingroup` entries for mux, drive-strength, and slew-rate register fields. Unused register categories are initialized to `-1`.
- `FUNCTION(fname)` builds `struct owl_pinmux_func` entries from `<fname>_groups` arrays.
- `PULLCTL_CONF`, `PAD_PULLCTL_CONF`, `ST_CONF`, and `PAD_ST_CONF` create register-field descriptors for pad pull control and Schmitt trigger enable bits.
- `PAD_INFO*` macros populate `struct owl_padinfo` with optional pull-control and Schmitt-trigger pointers.
- `OWL_GPIO_PORT()` creates indexed `struct owl_gpio_port` entries for ports A through F.
- `enum owl_pinconf_drv` defines common drive-strength hardware values for 2, 4, 8, and 12 mA.
- GPIO interrupt constants define control bits and interrupt type encodings used by the shared IRQ code.
- `struct owl_pinctrl_soc_data` is the main SoC contract: pin descriptors, function table, group table, pad-info table, GPIO count, port table, and optional pad-control conversion callbacks.
- `owl_pinctrl_probe()` is declared for SoC-specific platform drivers.

## Control flow

This header has no runtime control flow, but its macros shape the control flow in `pinctrl-owl.c`. A SoC file declares pin arrays, mux function enums, per-group pad/function arrays, group descriptors, function descriptors, pad-info descriptors, and GPIO port descriptors. The SoC file then aggregates those tables into `struct owl_pinctrl_soc_data`, which the shared probe uses to register pinctrl, pinmux, pinconf, GPIO, and IRQ behavior.

The shared driver interprets negative register offsets in `struct owl_pingroup` as unsupported configuration for that group. It interprets `NULL` `pullctl` or `st` pointers in `struct owl_padinfo` as unsupported pin-level pull or Schmitt configuration. The `padctl_arg2val` and `padctl_val2arg` callbacks let each SoC translate generic pinconf arguments to its own hardware bias encoding.

## Dependencies

The header assumes kernel definitions such as `ARRAY_SIZE`, `u8`, `u32`, `struct platform_device`, and `struct pinctrl_pin_desc` are available through including C files. It is tightly coupled to Linux pinctrl generic parameters and to the register names defined in each SoC file, such as `MFCTL0`, `PAD_DRV0`, `PAD_SR0`, `PAD_PULLCTL0`, and `PAD_ST0`.

## Integration points

The macros are used by `pinctrl-s500.c`, `pinctrl-s700.c`, and `pinctrl-s900.c` to produce consistent table layouts. `struct owl_pinctrl_soc_data` is the sole data object passed from those SoC drivers into `owl_pinctrl_probe()`. The GPIO port constants and `OWL_GPIO_PORT()` macro align the SoC files with the shared GPIO offset translation and IRQ mapping logic.

## Risks

- The macros depend on strict naming conventions: group arrays must be named `<group>_pads` and `<group>_funcs`, function group arrays must be named `<function>_groups`, and register macros must match the concatenated names.
- `PAD_INFO*` macros take pad identifiers and also reference generated symbol names, so mismatches between pad names and descriptor names fail at compile time or silently omit pinconf support if the wrong macro variant is used.
- Unsupported fields use `-1` in signed `int` register fields, so callers must preserve the negative checks before using offsets.
- `OWL_GPIO_PORT()` indexes by `OWL_GPIO_PORT_<port>`; sparse or reordered port definitions in a SoC file can break assumptions in parent IRQ mapping.
- The header does not validate register field widths or shifts; invalid SoC data will propagate to runtime MMIO operations.

## Test/build signals

The strongest signal is that all SoC files compile without missing generated symbols from the macros. Runtime signals include pinctrl group/function enumeration matching the declared tables, pinconf returning `-EINVAL` only for truly unsupported pads/groups, and GPIO offset translation matching the `ngpios` and port table. Adding or changing a SoC table should be validated with a full driver build because macro naming mistakes are compile-time failures.
