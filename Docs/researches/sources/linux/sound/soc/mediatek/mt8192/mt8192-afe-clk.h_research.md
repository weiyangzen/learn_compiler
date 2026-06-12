# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-clk.h

## Purpose

This header defines MT8192 audio clock register offsets, bit masks, clock IDs, APLL IDs, MCLK IDs, and the public clock-control interface consumed by the MT8192 AFE and DAI modules.

## Important APIs/Data Structures

The file declares register offsets for APLL, top clock, audio divider, and infracfg control registers such as `APLL1_CON0`, `CLK_AUDDIV_0`, `CLK_AUDDIV_2`, and `PERI_BUS_DCM_CTRL`. It defines per-field shift and mask macros for APLL divider power-down, MCLK source selection, and divider values.

The clock ID enum begins at `CLK_AFE` and ends at `CLK_NUM`; it is the index contract for `afe_priv->clk` and for the `aud_clks` name table in `mt8192-afe-clk.c`. `MT8192_APLL1` and `MT8192_APLL2` identify the 180.6336 MHz and 196.608 MHz APLL families. The MCLK enum maps logical outputs such as `MT8192_I2S0_MCK`, `MT8192_I2S4_BCK`, and `MT8192_I2S9_MCK` to the MCLK table in the C file.

The exported prototypes include platform clock lifecycle functions, APLL controls, APLL selection helpers, MCLK enable/disable functions, and audio internal bus parent selection.

## Control Flow

This header itself has no runtime control flow. It defines the numeric contracts used by `mt8192-afe-clk.c` when initializing clocks, by `mt8192-afe-pcm.c` when entering and leaving runtime PM, and by the I2S/TDM DAI files when selecting APLL and MCLK resources.

## Dependencies

The header forward-declares `struct mtk_base_afe` and does not include the full platform type. It depends on users including it alongside `mt8192-afe-common.h` or other headers that provide the complete AFE structure when dereferencing is needed.

## Integration Points

Clock IDs must stay aligned with the string table in `mt8192-afe-clk.c`; MCLK IDs must stay aligned with both `mt8192_afe_private.mck_rate` in `mt8192-afe-common.h` and the `mck_div[]` table. Register and bit-field macros are shared indirectly with runtime PM and DAI clock programming.

## Risks

The macros are hardware contracts. A shifted-mask typo can program the wrong bit field. In particular, the `APLL12_CK_DIV8_MASK_SFT` and `APLL12_CK_DIV9_MASK_SFT` definitions use shift zero despite their fields being declared at shifts 8 and 16, which is risky if the legacy divider path is revived. Adding a clock enum value without updating all indexed arrays would misroute clocks or exceed allocated tables.

## Test/Build Signals

Compilation validates macro and prototype visibility. Runtime validation is indirect: clock enable paths should find every `CLK_*` name, MCLK programming should generate requested rates, and suspend/resume should restore the audio bus and AFE clocks without regmap or CCF errors.
