# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_hdmi_ddc_clk.c

## Purpose
`sun4i_hdmi_ddc_clk.c` implements a small common-clock provider for the HDMI DDC clock used by the legacy Allwinner HDMI controller. It computes and programs M/N divider values into the HDMI DDC clock register field.

## Important APIs/Data Structures
`struct sun4i_ddc` embeds `struct clk_hw` and stores the parent `struct sun4i_hdmi`, a regmap field for the DDC clock bits, the hardware pre-divider, and the M divider offset. Clock operations are `sun4i_ddc_recalc_rate()`, `sun4i_ddc_determine_rate()`, and `sun4i_ddc_set_rate()`. The public creation function is `sun4i_ddc_create()`.

## Control Flow
`sun4i_ddc_create()` gets the parent clock name, allocates DDC clock state, allocates the variant-selected DDC clock regmap field, fills `clk_init_data`, copies variant divider parameters, and registers `hdmi-ddc` as a managed clock. Rate calculation brute-forces 16 M values and 8 N values, selecting the closest rate not exceeding the requested rate. Set-rate writes the chosen divider fields with `SUN4I_HDMI_DDC_CLK_M()` and `SUN4I_HDMI_DDC_CLK_N()`. Recalc reads current register bits and reconstructs the effective rate.

## Dependencies
The file depends on the common clock framework, regmap fields, and `sun4i_hdmi.h` for variant data and bitfield macros.

## Integration Points
The main HDMI driver calls `sun4i_ddc_create()` after it has initialized `struct sun4i_hdmi`, the regmap, and variant data. The resulting `hdmi->ddc_clk` is used by the HDMI DDC/I2C path to clock EDID transactions.

## Risks
The divider search intentionally never selects a rate above the target, so the final DDC clock can be lower than requested. If no candidate improves over zero, M/N remain zero and the resulting clock may be invalid. Correctness depends on variant-specific `ddc_clk_pre_divider`, `ddc_clk_m_offset`, and reg field definitions.

## Test/Build Signals
Build requires HDMI support compiling this helper into `sun4i-drm-hdmi`. Runtime validation includes registering the `hdmi-ddc` clock, setting it to standard DDC/I2C rates, reading back expected rates, and successful EDID transfers without DDC timeout or FIFO errors.
