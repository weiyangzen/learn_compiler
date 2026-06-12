# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-39x.c

## Purpose

This file provides the Marvell Armada 39x pinctrl description for the shared MVEBU pinctrl core. It models MPP pins 0-59 for the 88F6920, 88F6925, and 88F6928 variants, maps each pin to possible mux functions, and registers a built-in platform driver named `armada-39x-pinctrl`.

## Important APIs/data structures

- `armada_39x_mpp_modes[]` is the main pin/function table, using `MPP_MODE()` and `MPP_VAR_FUNCTION()` to describe GPIO and peripheral functions.
- Variant bits `V_88F6920`, `V_88F6925`, `V_88F6928`, `V_88F6920_PLUS`, and `V_88F6925_PLUS` gate functions that are only present on some Armada 39x parts.
- `armada_39x_pinctrl_of_match[]` maps compatible strings to variant masks through `.data`.
- `armada_39x_mpp_controls[]` defines one unnamed `mvebu_mmio_mpp_ctrl` range over MPP 0-59.
- `armada_39x_mpp_gpio_ranges[]` exposes two GPIO ranges: 0-31 and 32-59.
- `armada_39x_pinctrl_probe()` fills `struct mvebu_pinctrl_soc_info` and calls `mvebu_pinctrl_simple_mmio_probe()`.

## Control flow

The platform bus matches one of the Armada 39x compatible strings, then `armada_39x_pinctrl_probe()` reads the match-data variant mask with `device_get_match_data()`. It populates the static `armada_39x_pinctrl_info`, sets the mode count to the single control range size, attaches the info as `pdev->dev.platform_data`, and delegates MMIO mapping plus pinctrl registration to the MVEBU core. The shared core creates one group per unnamed MPP pin, filters settings by variant, builds function-to-group tables, and registers GPIO ranges.

## Dependencies

This file depends on Linux platform, OF, property, pinctrl, and MMIO support, and on `pinctrl-mvebu.h` for the table macros and `mvebu_pinctrl_simple_mmio_probe()`. Runtime operation assumes the DT node supplies the MMIO resource used by the generic MVEBU MPP get/set helpers.

## Integration points

Device tree uses compatible strings such as `marvell,mv88f6920-pinctrl` and the MVEBU binding properties consumed by the core, especially `marvell,function` and `marvell,pins`. GPIO users integrate through pinctrl GPIO ranges and the generic MPP GPIO setting named `gpio`.

## Risks

The table is dense and value-driven, so wrong mux values or variant masks can silently expose an unavailable function or hide a valid one. `soc->nmodes` is derived from `npins`, so the mode table must remain contiguous for all 60 pins. Because the static `armada_39x_pinctrl_info` is reused, it assumes a single instance or equivalent immutable SoC data after probe.

## Test/build signals

Build coverage should compile this file with the MVEBU core and verify the `mvebu_mmio_mpp_ctrl` symbol references. Runtime signals include successful platform driver registration, MMIO resource mapping, `registered pinctrl driver`, expected groups `mpp0` through `mpp59`, correct variant filtering for SATA/audio/TDM-related pins, and GPIO range registration for both banks.
