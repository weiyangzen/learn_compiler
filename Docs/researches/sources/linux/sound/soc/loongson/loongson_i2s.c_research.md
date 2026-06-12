# Research: sources/linux/sound/soc/loongson/loongson_i2s.c

## Purpose

This file provides the shared Loongson I2S DAI implementation used by both PCI and platform bus drivers, including stream trigger control, clock-divider programming, DAI format handling, and PM regcache support.

## Important APIs and Data Structures

- `loongson_i2s_dai` exports one playback/capture CPU DAI named `loongson-i2s`.
- `loongson_i2s_dai_ops` includes probe, trigger, hw_params, set_sysclk, and set_fmt.
- `loongson_i2s_pm` exports suspend/resume regcache operations.
- `struct loongson_i2s` stores bus-provided regmap, clock rates, revision, and DMA metadata.

## Control Flow

DAI probe initializes playback/capture DMA data and driver data. `hw_params` computes BCLK and MCLK ratios differently for revision 0 and revision 1 hardware and writes `LS_I2S_CFG`/`LS_I2S_CFG1`. `set_sysclk` stores the desired master clock. `set_fmt` validates I2S or right-justified format, optionally enables MCLK and/or master mode, and polls readiness bits for revision 1. Trigger toggles TX/RX and DMA enable bits. Suspend switches regmap to cache-only; resume marks it dirty and syncs.

## Dependencies

It depends on regmap, ASoC, PCM parameter helpers, and state populated by the PCI or platform probe code.

## Integration Points

Both `loongson_i2s_pci.c` and `loongson_i2s_plat.c` register this DAI and provide component/PCM implementations. The machine driver programs sysclk through this DAI.

## Risks

Clock divider formulas depend on valid `clk_rate` and `sysclk`; missing `set_sysclk` may produce bad ratios. Revision-specific handling must match hardware. Readiness polls only warn in format setup, so later stream failures may be indirect.

## Test and Build Signals

Build signals are exported `loongson_i2s_dai` and `loongson_i2s_pm` users resolving. Runtime signals include correct sysclk setting from the card driver, valid BCLK/MCLK readiness, and TX/RX enable bits changing on trigger.
