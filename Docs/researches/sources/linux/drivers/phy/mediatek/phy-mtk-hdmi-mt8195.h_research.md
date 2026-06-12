# Research: sources/linux/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.h

## Purpose
- Defines MT8195 HDMI PHY register offsets and bitfield masks used by `phy-mtk-hdmi-mt8195.c`.
- Centralizes PLL, HDMI 2.0 clock, analog, driver, regulator, and control register definitions.

## Important APIs/Data Structures
- Constants such as `PCW_DECIMAL_WIDTH`, `PLL_PREDIV`, and `PLL_FBKDIV_HS3` define PLL calculation assumptions.
- `HDMI_1_CFG_*`, `HDMI_1_PLL_CFG_*`, `HDMI20_CLK_CFG`, `HDMI_ANA_CTL`, and `HDMI_CTL_*` offsets describe the MT8195 register map.
- `GENMASK()` and `BIT()` masks name individual analog, PLL, divider, FRL, TMDS, and 5 V power fields.

## Control Flow
- This header has no executable control flow.
- It shapes control flow in the C file by providing valid field encodings for PLL setup, power sequencing, and TMDS ratio switching.

## Dependencies
- Includes clock provider and type headers for shared driver context.
- Requires Linux bit macros through included headers used by the C file.

## Integration Points
- Included only by the MT8195 HDMI PHY implementation in this work item.
- Register definitions are consumed by MediaTek helper macros such as `mtk_phy_update_field()`.

## Risks
- Incorrect masks or offsets would silently misprogram HDMI analog hardware.
- Header constants encode 26 MHz-reference PLL assumptions indirectly through the C implementation.

## Test/Build Signals
- Build signal is successful compilation of `phy-mtk-hdmi-mt8195.c`.
- Runtime validation is correct PLL lock/rate behavior and HDMI output across low and high TMDS rates.
