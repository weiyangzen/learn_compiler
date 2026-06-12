# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdm670-lpass-lpi.c

## Purpose

This file describes the SDM670 LPASS LPI pin controller. It covers low-power audio pins for DMIC, I2S1, PDM, SLIMbus clock, MCLK, comparator receive, and LPASS codec reset, using the shared LPASS LPI pinctrl implementation.

## Important APIs and Data Structures

- `enum lpass_lpi_functions` declares mux IDs for comparator receive, two DMIC pairs, I2S1 clock/data/word-select, `lpi_cdc_rst`, `mclk0`, PDM receive/sync/transmit, `slimbus_clk`, GPIO, and the placeholder mux.
- `sdm670_lpi_pinctrl_pins` declares 32 pins named `gpio0` through `gpio31`.
- Per-function `*_groups` arrays map functions to their available GPIO group names.
- `sdm670_lpi_pinctrl_groups` uses `LPI_PINGROUP()` for all 32 pins. Many low-numbered pins have no alternate function, while pins 8-11 cover I2S1 and pins 18-29 cover SLIMbus, MCLK/PDM, comparator, DMIC, and codec reset functions.
- `sdm670_lpi_pinctrl_functions` exposes the mux function table.
- `sdm670_lpi_pinctrl_data` sets pins, groups, functions, and the `LPI_FLAG_SLEW_RATE_SAME_REG` flag.

## Control Flow

The platform driver is registered by `module_platform_driver(sdm670_lpi_pinctrl_driver)`. Device Tree matching for `qcom,sdm670-lpass-lpi-pinctrl` supplies the variant data. Probe and remove are delegated to `lpi_pinctrl_probe` and `lpi_pinctrl_remove`, so the local file has no custom runtime setup beyond static data selection.

## Dependencies

The driver includes kernel, module, OF, platform-device, and pinctrl headers. It depends on `pinctrl-lpass-lpi.h` for LPI pinctrl data structures, macros, flags, and common probe/remove callbacks.

## Integration Points

- Device Tree compatible: `qcom,sdm670-lpass-lpi-pinctrl`.
- Platform driver name: `qcom-sdm670-lpass-lpi-pinctrl`.
- Audio and codec DT nodes consume group/function names such as `i2s1_clk`, `pdm_rx`, `dmic2_data`, `slimbus_clk`, and `lpi_cdc_rst`.
- The `LPI_FLAG_SLEW_RATE_SAME_REG` flag tells the shared core how to program slew-rate bits for this variant.

## Risks

- Some functions appear in non-first mux slots, for example I2S1 entries on GPIOs 8-11 and codec reset on GPIO29; mux slot mistakes are easy to miss at build time.
- GPIO29 exposes both `dmic2_data` and `lpi_cdc_rst`, so board pinctrl states must avoid conflicting users.
- Many pins are declared without alternate functions. Removing them as unused would break GPIO numbering and DT compatibility.
- Function-to-group arrays must stay aligned with `LPI_FUNCTION()` entries and `LPI_PINGROUP()` mux names.

## Test and Build Signals

The file has OF module-table metadata, author/description/license metadata, and `module_platform_driver()` registration. Build validation checks enum names, group arrays, and LPI macro references. Runtime validation should include successful probe of `qcom,sdm670-lpass-lpi-pinctrl`, enumeration of 32 pins, GPIO behavior on pins with no alternate function, and audio state tests for I2S1, DMIC, PDM, SLIMbus clock, MCLK, and codec reset.
