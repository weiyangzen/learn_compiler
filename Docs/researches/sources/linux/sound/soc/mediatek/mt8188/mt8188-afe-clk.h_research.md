# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-afe-clk.h

## Purpose
`mt8188-afe-clk.h` is the public clock-control contract for the MT8188 AFE sound driver. It defines the clock ids, audio PLL ids, MCLK source selectors, and function prototypes shared between the platform driver and individual DAI implementations.

## Important APIs and Data Structures
- `APLL1_W_NAME` and `APLL2_W_NAME` provide stable DAPM supply names used by eTDM routes.
- The first enum defines `MT8188_CLK_*` ids for crystal, APLL parents, divider clocks, mux clocks, ADSP audio 26M, audsys gates, memif gates, and `MT8188_CLK_NUM`.
- The APLL enum defines `MT8188_AUD_PLL1` through `MT8188_AUD_PLL5`, plus `MT8188_AUD_PLL_NUM`.
- The MCLK source enum defines `MT8188_MCK_SEL_26M`, `MT8188_MCK_SEL_APLL1` through `MT8188_MCK_SEL_APLL5`, and `MT8188_MCK_SEL_NUM`.
- Prototypes expose MCLK source/rate selection, APLL selection by rate/name, clock initialization, generic clock enable/disable/rate/parent helpers, APLL enable/disable helpers, and main/register-clock helpers.

## Control Flow
This header does not implement runtime control flow, but it defines the ids consumed by `mt8188-afe-clk.c` and DAI files. The usual flow is: platform probe calls `mt8188_afe_init_clock()`, DAIs call set-rate/parent or APLL helpers during hw_params and DAPM events, and runtime PM calls the register/main clock helpers during resume/suspend.

## Dependencies
The header forward-declares `struct mtk_base_afe` and uses `struct clk` in prototypes, relying on including C files to include the appropriate Linux clock declarations. Its enum values must remain synchronized with the clock-name table in `mt8188-afe-clk.c` and with the audsys clock-id/header pair.

## Integration Points
Included by `mt8188-afe-pcm.c`, `mt8188-dai-adda.c`, `mt8188-dai-dmic.c`, `mt8188-dai-etdm.c`, `mt8188-dai-pcm.c`, and the clock implementation. It is the main cross-file API for clock access from DAI code without exposing `struct mt8188_afe_private` internals beyond the shared `clk` array.

## Risks
- Enum ordering is ABI-like inside this driver: if an id is inserted without updating `aud_clks[]`, callers may use the wrong clock handle.
- MCLK selector enums include APLL3/APLL4/APLL5, but the implementation only maps 26M, APLL1, and APLL2 in `mt8188_afe_get_mclk_source_clk_id()`.
- Because prototypes accept raw `struct clk *`, callers must ensure the relevant clock id was resolved in `mt8188_afe_init_clock()`.

## Test and Build Signals
Compiler errors will catch missing prototypes and some incomplete clock declarations. Stronger validation is probe-time `devm_clk_get()` success for every enum/name pairing and audio-path tests that exercise both 48 kHz-family and 44.1 kHz-family rates, forcing APLL1/APLL2 selection through the declared helpers.
