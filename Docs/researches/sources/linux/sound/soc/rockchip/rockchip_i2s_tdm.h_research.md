# Research: sources/linux/sound/soc/rockchip/rockchip_i2s_tdm.h

## Purpose
This header defines the Rockchip I2S/TDM register map, bitfields, TDM-specific helpers, and SoC GRF hiword-update constants used by `rockchip_i2s_tdm.c`.

## Important APIs/Data Structures
It provides TX/RX path selection macros, channel/sample-format fields, clock and DMA controls, interrupt/clear/transfer fields, TDM frame and slot fields, clock-divider fields, register offsets through `I2S_CLKDIV`, and `HIWORD_UPDATE()`-based GRF constants for PX30, RK1808, RK3308, RK3568, and RV1126 routing.

## Control Flow
There is no executable control flow. The controller driver uses these macros to construct regmap writes and SoC-specific GRF updates for TRCM, MCLK direction, SCLK/LRCK source, and data-lane route programming.

## Dependencies
The header depends on bitfield helpers such as `GENMASK`, `BIT`, and `FIELD_PREP_WM16_CONST` from included kernel headers. Its values are coupled to Rockchip I2S/TDM controller and GRF register layouts.

## Integration Points
`rockchip_i2s_tdm.c` consumes this header for all controller register access and for the SoC `txrx_config` tables. Device-tree compatible match data selects which GRF constants are applied at runtime.

## Risks
The path and clock macros encode SoC-specific bit positions; incorrect use can route clocks or data lanes to the wrong source. Several field helpers subtract one from widths/dividers, so zero or out-of-range caller values produce invalid encodings. GRF constants are write-mask hiword values, so they must not be treated as plain register contents.

## Test/Build Signals
Compile coverage of `rockchip_i2s_tdm.c` is the primary build signal. Runtime confidence comes from successful playback/capture/TDM operation on each SoC-specific compatible and correct TRCM clock routing observed through audio behavior or register tracing.
