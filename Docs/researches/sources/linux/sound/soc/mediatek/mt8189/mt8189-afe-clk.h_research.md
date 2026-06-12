# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-afe-clk.h

## Purpose

`mt8189-afe-clk.h` declares the public MT8189 AFE clock-control interface and the numeric clock IDs used by the clock implementation and DAI drivers. It is the header contract for selecting APLLs, indexing retrieved clocks, controlling MCLKs, and enabling/disabling the AFE main and register-access clocks.

## Important APIs and Data Structures

- `APLL1_W_NAME` and `APLL2_W_NAME` are string identifiers accepted by `mt8189_get_apll_by_name`.
- The APLL enum defines `MT8189_APLL1` and `MT8189_APLL2`.
- The clock-ID enum assigns indexes for top muxes, PLL roots, divided PLL clocks, APLL12 dividers, I2S/FMI2S/TDM mux selectors, `clk26m`, peripheral audio clocks, and `MT8189_CLK_NUM`.
- Public prototypes cover MCLK control, APLL selection/rate lookup, clock initialization, generic clock enable/disable wrappers, APLL1/APLL2 lifecycle, main clock lifecycle, and register-read/write clock lifecycle.

## Control Flow

This header has no runtime control flow. It defines the IDs and prototypes used by callers to enter `mt8189-afe-clk.c`. The intended flow is: initialize clocks during AFE probe, enable main or register-access clocks around hardware use, enable an APLL as needed for a rate family, enable the target MCLK divider, and disable resources in reverse order.

## Dependencies

The header forward-declares `struct mtk_base_afe` and uses `struct clk` in function prototypes. Translation units including this header need the actual definitions from MediaTek common AFE headers or Linux clock headers when dereferencing those types. The enum values must stay synchronized with `aud_clks[]` and `mck_div[]` in `mt8189-afe-clk.c`.

## Integration Points

MT8189 DAI implementations include this header to request APLL and MCLK changes for I2S, TDM, PCM, and ADDA paths. The AFE platform driver includes it to initialize clock storage and manage main/reg-rw clock availability. The enum values are also the stable indexes into `mt8189_afe_private::clk`.

## Risks

Changing enum order without updating `aud_clks[]` and `mck_div[]` will make clock indexes resolve to the wrong CCF clocks. Adding a new clock ID requires updating both `MT8189_CLK_NUM` consumers and the clock-name table. The API exposes raw integer IDs for APLLs and MCLKs, so invalid caller input relies on implementation-side validation.

## Test and Build Signals

Build signals include successful compilation of all MT8189 DAI/platform sources that include this header and no missing prototypes for clock helpers. Runtime signals include correct clock retrieval count matching `MT8189_CLK_NUM`, successful rate-family selection through `mt8189_get_apll_by_rate`, and DAI stream setup using the declared MCLK/APLL helpers without invalid-ID warnings.
