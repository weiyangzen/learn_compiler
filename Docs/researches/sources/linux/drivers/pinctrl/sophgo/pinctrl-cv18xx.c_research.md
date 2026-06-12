# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-cv18xx.c

## Purpose

This file implements the shared pinctrl, pinmux, and pinconf operations for Sophgo CV18xx-style controllers. SoC-specific files provide tables and voltage mappings, while this file handles DT validation, power-domain tracking, MMIO access to `"sys"`/`"rtc"` register areas, mux programming, and generic pin configuration translation.

## Important APIs/Data Structures

`struct cv1800_priv` stores per-power-domain voltage selections and two mapped register bases. `cv1800_pctrl_ops`, `cv1800_pmx_ops`, and `cv1800_pconf_ops` are exported pinctrl operation tables. `cv1800_cfg_ops` is the bridge consumed by `sophgo_pinctrl_probe`; it supplies init, mux validation, group validation, DT post-processing, config computation, config writes, and mux writes. Important helpers include `cv1800_dt_get_pin_mux`, `cv1800_dt_get_pin_mux2`, `cv1800_set_power_cfg`, `cv1800_verify_pinmux_config`, and `cv1800_pinconf_compute_config`.

## Control Flow

Probe enters via the common Sophgo layer and calls `cv1800_pinctrl_init`, which allocates `cv1800_priv`, allocates `power_cfg`, and maps `"sys"` and `"rtc"` resources. DT map parsing is common, but callbacks here verify mux limits, enforce that a group shares the same IO type and power domain, and require a valid `power-source` of 1800 or 3300. Setting mux writes the primary mux register and, if present, a secondary mux register. Pinconf get/set reads or updates the per-pin conf register using masks for pull-up, pull-down, drive, Schmitt, bus hold, and slew rate.

## Dependencies

The implementation depends on `pinctrl-cv18xx.h`, `pinctrl-sophgo.h`, generic pinconf constants, pinctrl utility helpers, and `dt-bindings/pinctrl/pinctrl-cv18xx.h` for invalid mux encoding. It relies on SoC-specific `sophgo_vddio_cfg_ops` to convert between register encodings and physical values.

## Integration Points

This file is shared by CV1812H, SG2000, and SG2002 data files. It integrates with DT through `pinmux` and `power-source` properties and with the common Sophgo layer through `sophgo_pctrl_dt_node_to_map`, `sophgo_pmx_set_mux`, and `sophgo_pconf_*`. Debug output includes BGA position, power-domain name, IO type, mux registers, and conf register values.

## Risks

`power_cfg` defaults to zero until DT parsing records `power-source`; electrical conversions may fail if pinconf is requested without a valid power source. Group validation rejects mixed IO type or power-domain groups, which is correct for shared config but may surprise DTS authors. `cv1800_set_pinmux_config` calculates the mux2 register address unconditionally before testing whether mux2 is used; table metadata must keep unused mux2 fields harmless. The typo-like `PIN_MUX_INVALD` dependency must match the binding.

## Test/Build Signals

Build signals include exported symbol resolution for the SoC files. Runtime validation should cover DT groups with mux-only pins, mux2 pins, invalid mux values, mixed-domain groups, both 1.8 V and 3.3 V power sources, and pinconf get/set for pull, drive, Schmitt, slew, and bus hold.
