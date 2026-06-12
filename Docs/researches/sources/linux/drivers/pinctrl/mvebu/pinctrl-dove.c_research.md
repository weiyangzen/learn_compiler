# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-dove.c

## Purpose

This file provides the Marvell Dove pinctrl driver using the MVEBU core, but with several Dove-specific register selectors layered behind the common MPP control interface. It handles normal MPP registers, PMU signal select registers, MPP4 group selectors, global-config-controlled NAND/TWSI/audio selectors, GPIO ranges, and legacy DT resource fallbacks.

## Important APIs/data structures

- Register constants define MPP, PMU, MPP4, and global config offsets and selector bits.
- Global state includes `mpp4_base`, `pmu_base`, `gconfmap`, and `clk`.
- Custom control callbacks include `dove_pmu_mpp_ctrl_get/set()`, `dove_mpp4_ctrl_get/set()`, `dove_nand_ctrl_get/set()`, `dove_audio0_ctrl_get/set()`, `dove_audio1_ctrl_get/set()`, and `dove_twsi_ctrl_get/set()`.
- `dove_audio1_ctrl_gpio_req()` and `dove_audio1_ctrl_gpio_dir()` provide special GPIO capability checks for MPP 52-57.
- `dove_mpp_controls[]` mixes unnamed one-pin controls, named multi-pin controls, and function controls for audio0 and TWSI pseudo-pins.
- `dove_mpp_modes[]` maps MPPs and named groups to mux settings.
- `dove_pinctrl_probe()` maps resources, initializes regmap fallback, and calls `mvebu_pinctrl_probe()`.

## Control flow

Probe attaches the matched `dove_pinctrl_info`, enables the PDMA clock, maps the primary MPP resource, allocates one control-data entry per control, and points each entry at the primary base. It then maps MPP4 and PMU resources from DT if present, otherwise computes hardcoded fallback addresses from the internal register base. It tries `syscon_regmap_lookup_by_compatible("marvell,dove-global-config")` for global config and falls back to an MMIO regmap if needed. After resource setup, the MVEBU core builds groups and functions from the mixed control/mode table.

## Dependencies

The file depends on platform resources, MMIO, clocks, regmap, syscon, OF/property APIs, and the MVEBU pinctrl core. The global config path depends on either a `marvell,dove-global-config` syscon or valid fallback register placement.

## Integration points

The driver matches `marvell,dove-pinctrl`. It integrates with MVEBU DT pin states through `marvell,function` and `marvell,pins`, and exposes three GPIO ranges covering GPIO 0-71. It also integrates with the clock framework to keep the PDMA/global MPP configuration block active.

## Risks

This driver has global base pointers and a global clock pointer, so multiple instances would be unsafe. Legacy fallback resources are firmware compatibility aids but risk mapping wrong addresses if the primary resource is unexpected. Audio1 GPIO behavior depends on current mux configuration and deliberately refuses some GPIO requests to avoid breaking active functions. Error exits disable the clock, but there is no remove path to disable it after successful probe.

## Test/build signals

Build signals include successful compilation with regmap, syscon, and clk APIs. Runtime signals include PDMA clock enable, successful mapping of primary, MPP4, PMU, and global config regions, warning visibility for fallback paths, successful pinctrl registration, correct behavior for named groups like `mpp_camera`, `mpp_audio1`, `mpp_nand`, `audio0`, and `twsi`, and GPIO request tests for MPP 52-57 under different audio1 configurations.
