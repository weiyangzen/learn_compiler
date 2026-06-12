# Research: sources/linux/sound/soc/mediatek/mt2701/mt2701-afe-clock-ctrl.h

## Purpose
This header exposes the MT2701 clock-control API used by the AFE PCM platform driver.

## Important APIs/Data Structures
- `mt2701_init_clock()` initializes base, I2S, and optional BT clocks.
- `mt2701_afe_enable_clock()` and `mt2701_afe_disable_clock()` manage global audio/AFE clocks.
- `mt2701_afe_enable_i2s()` and `mt2701_afe_disable_i2s()` manage stream-direction I2S path clocks.
- `mt2701_afe_enable_mclk()` and `mt2701_afe_disable_mclk()` manage the exported master clock for an I2S ID.
- `mt2701_enable_btmrg_clk()` and `mt2701_disable_btmrg_clk()` manage BT merge-interface clocks.
- `mt2701_mclk_configuration()` programs MCLK parent and divider.

## Control Flow
The header defines call boundaries only. Typical order is init during probe, global enable during runtime resume, MCLK enable/configure during DAI startup/prepare, I2S enable during prepare, and the reverse order during shutdown/suspend.

## Dependencies
It forward-declares `struct mtk_base_afe` and `struct mt2701_i2s_path`, relying on implementation files to include the full definitions.

## Integration Points
`mt2701-afe-pcm.c` is the main consumer. The prototypes allow clock logic to be linked with the platform driver through the Makefile's combined `snd-soc-mt2701-afe-y` object.

## Risks
The header exposes raw IDs and path pointers without local validation. Callers must pass valid I2S IDs and initialized `mt2701_i2s_path` objects.

## Test/Build Signals
Compilation of `mt2701-afe-pcm.c` against this header and successful linkage with `mt2701-afe-clock-ctrl.c` are the primary build signals. Runtime signal is stream setup completing without clock errors.
