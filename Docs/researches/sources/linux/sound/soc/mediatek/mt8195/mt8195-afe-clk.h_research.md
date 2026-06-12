# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-afe-clk.h

## Purpose

`mt8195-afe-clk.h` is the public clock-control interface for the MT8195 AFE driver. It defines stable clock IDs, MCLK source selectors, audio PLL IDs, and the function prototypes used by MT8195 platform and DAI code to initialize and operate audio clocks.

## Important APIs/Data Structures

- The `MT8195_CLK_*` enum enumerates xtal, APLL sources, divider clocks, muxes, infrastructure gates, AFE gates, ADDA gates, I2S/TDM/HDMI gates, ASRC gates, A1/A2 system clocks, PCMIF, and per-memif gates. `MT8195_CLK_NUM` sizes the clock array.
- The `MT8195_MCK_SEL_*` enum defines user-facing MCLK source selectors, including 26 MHz, APLL1-APLL5, and HDMI RX APLL.
- The `MT8195_AUD_PLL*` enum defines tuner IDs for APLL1 through APLL5.
- Function declarations cover MCLK lookup/rate/default selection, initial clock discovery, generic clock enable/disable/prepare helpers, atomic clock helpers, rate/parent setting, main AFE clock sequencing, and register-read/write clock sequencing.

## Control Flow

This header has no executable flow. It constrains control flow in `mt8195-afe-clk.c` and users by making clock IDs array indexes into `mt8195_afe_private::clk`, while MCLK and APLL selectors determine which source and tuner paths are used during stream setup and main-clock management.

## Dependencies

The header forward-declares `struct mtk_base_afe` and relies on users including a definition for `struct clk` where needed. It must remain synchronized with the clock-name table in `mt8195-afe-clk.c` and with clock references in MT8195 DAI/PCM implementation files.

## Integration Points

DAI implementations include this header when they need to enable per-interface clocks, set MCLK rates or parents, or select an APLL family for a sample rate. The platform probe path uses `mt8195_afe_init_clock()` to populate clock handles before any DAI driver can use the enum IDs.

## Risks

The enum order is ABI-like within the driver because it indexes `aud_clks[]` and `afe_priv->clk`; inserting or reordering values without updating the implementation will bind the wrong clocks. MCLK selectors include values that may not be fully supported by helper implementations. Atomic helpers must only be used for clocks already prepared by non-atomic paths.

## Test/Build Signals

Compile all MT8195 AFE and DAI files that include this header. Runtime validation should cover clock lookup for every `MT8195_CLK_*` ID, rate selection through `mt8195_afe_get_default_mclk_source_by_rate()`, and stream paths that exercise I2S, TDM, HDMI, ADDA, PCMIF, and memif gates.
