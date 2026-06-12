# Research: sources/linux/drivers/pinctrl/renesas/pinctrl.c

## Purpose
This file provides the common SuperH/Renesas SH-PFC pinctrl, pinmux, and pinconf implementation used by SoC-specific `sh_pfc_soc_info` tables. It turns static SoC pin/group/function/register descriptions into Linux pinctrl operations and implements shared bias, drive-strength, GPIO request, and DT mapping behavior.

## Important APIs/data structures
`struct sh_pfc_pinctrl` links the generic pinctrl device and descriptor to a `struct sh_pfc`, generated `pinctrl_pin_desc` array, and per-pin runtime `struct sh_pfc_pin_config`. `sh_pfc_pin_config` tracks whether a GPIO has been enabled and which mux mark was applied. Public entry points include `sh_pfc_register_pinctrl()`, `rcar_pin_to_bias_reg()`, `rcar_pinmux_get_bias()`, `rcar_pinmux_set_bias()`, `rmobile_pinmux_get_bias()`, and `rmobile_pinmux_set_bias()`.

The main operation tables are `sh_pfc_pinctrl_ops`, `sh_pfc_pinmux_ops`, and `sh_pfc_pinconf_ops`. Shared helpers include DT map construction, mux application with `sh_pfc_config_mux()`, GPIO request/free integration, drive-register lookup, pinconf validation, and group config iteration.

## Control flow
`sh_pfc_register_pinctrl()` allocates the common state, maps SoC pins into pin descriptors with `sh_pfc_map_pins()`, fills the pinctrl descriptor from `pfc->info`, registers pinctrl, and enables it. Group/function enumeration directly returns arrays from `pfc->info`.

When OF support is enabled, DT nodes are converted into mux and config maps. A node must include a `function` or at least one pinconf property, and must reference `pins` or `groups`. Function maps are emitted for groups, while config maps can target pins and groups.

Muxing checks that no target pin is currently enabled as GPIO, then calls `sh_pfc_config_mux()` for each group's mux mark and records the mark. GPIO request may configure GPIO mux type when GPIO handling is external; GPIO free restores any saved function mux. Pinconf validates support from `struct sh_pfc_pin.configs`, delegates bias to SoC operations, handles drive strength through `drive_regs`, and controls power source through SoC `pin_to_pocctrl()`. Group config set applies the same configs to every group pin.

## Dependencies
This file depends on `core.h`, `sh_pfc.h`, the Linux pinctrl/pinmux/pinconf frameworks, OF parsing when enabled, spinlocks, MMIO helpers, and the lower-level SH-PFC core functions such as `sh_pfc_get_pin_index()`, `sh_pfc_config_mux()`, `sh_pfc_read()`, and `sh_pfc_write()`. SoC-specific behavior is supplied through `struct sh_pfc_soc_info` and its optional operations.

## Integration points
SoC drivers call `sh_pfc_register_pinctrl()` after initializing `struct sh_pfc` and its `info` table. Pinctrl consumers use SoC-defined groups/functions and generic pinconf properties. GPIO integration is coordinated with the SH-PFC GPIO side through pinmux GPIO callbacks and the `pfc->gpio` flag. Bias helpers are exported in the header for R-Car and R-Mobile SoC operation tables.

## Risks
The driver intentionally refuses mux changes when a GPIO is already enabled, so consumers can hit `-EBUSY` if states are ordered incorrectly. Pinconf support depends on accurate per-pin capability flags and SoC ops; missing ops return `-ENOTSUPP`. Drive strength conversion assumes a 24 mA full-scale value with 2-bit or wider fields, which may not fit future hardware without changes. DT map allocation duplicates config arrays per map and must be freed consistently by `sh_pfc_dt_free_map()`.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_OF` and with optional `CONFIG_PINCTRL_SH_PFC_GPIO`. Runtime signals include successful pinctrl registration through `sh_pfc_register_pinctrl()`, correct group/function enumeration from SoC tables, DT state mapping, mux rejection while GPIO is active, GPIO request/free mux restoration, and pinconf get/set readback for bias, drive strength, and power source on SoCs that advertise those capabilities.
